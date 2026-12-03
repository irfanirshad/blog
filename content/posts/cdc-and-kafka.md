---
title: "CDC and Kafka: Getting Database Changes Out Without Losing Any"
date: 2026-12-04T05:00:00+05:30
author: Irfan Irshad
cover: /img/cdc-and-kafka/cover.jpg
categories:
  - ENG
tags:
  - Kafka
  - CDC
  - Databases
  - Distributed Systems
---

Putting Kafka in the middle is the easy part. The hard part is getting every change *into* Kafka, exactly as the database saw it, even when a process dies halfway.

<!--more-->

<small>*Cover: a seismograph drum at Weston Observatory, photo by [Z22](https://commons.wikimedia.org/wiki/File:Seismogram_at_Weston_Observatory.JPG), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). A seismograph writes down every movement, in order, as it happens. That's what change data capture reads.*</small>

At SNE Realty I used Kafka and Node.js to keep property listings in sync across the company's systems: the listing database, search, and the screens the sales team used. When a price changed or a property was let out, every system had to know, quickly, so nobody showed a customer something that was no longer available.

Kafka handled the fan-out well. The question that took more thought was the one before it: **how does a change get from the database into Kafka reliably?** That question has a name, change data capture (CDC), and it's worth understanding properly, because the obvious answer is wrong.

## The obvious answer: write to both

The first version almost everyone writes looks like this:

```python
def update_price(listing_id, price):
    db.execute("UPDATE listings SET price = %s WHERE id = %s", (price, listing_id))
    db.commit()
    kafka.send("listing-changes", key=listing_id, value={"id": listing_id, "price": price})
```

It works in testing. In production it has a hole in it:

```text
 listing service ──1. UPDATE price──►  database        price = 90,000   ✓
        │
        └──────2. publish event──X──►  Kafka ───►  search index   price = 80,000
                    (crash here)
```

If the process dies, is redeployed, or loses the network between step 1 and step 2, the database has the new price and Kafka never hears about it. Search keeps showing the old price, and nothing anywhere says the two disagree. Reversing the order doesn't help: publish first, and a failed commit leaves Kafka announcing a change that never happened.

This is the **dual-write problem**. The database and Kafka are two systems with no shared transaction, so no ordering of the two calls makes them succeed or fail together. Retries don't fix it either, because the process that would retry is the one that died.

There's a quieter version too. Two requests update the same listing at nearly the same time. The database applies them in one order, but the two `send()` calls can land in Kafka in the other order. Now every consumer ends up with the *older* price, permanently.

## The database already keeps a diary

Every serious database writes each change to a log *before* it touches the table itself. That's how it survives a crash: on restart it replays the log.

- **PostgreSQL** has the write-ahead log (WAL).
- **MySQL** has the binary log (binlog).
- **MongoDB** has the oplog, and exposes it to applications as change streams.

That log is the database's own record of what happened, in commit order, including deletes. A transaction that rolled back never appears in it. **CDC means reading that log and turning each entry into an event.** The application goes back to writing only to its database, and a separate process does the publishing:

```text
 listing service ──► database ──► transaction log ──► CDC connector ──► Kafka topic ──► search index
  (writes only                    (WAL / binlog /     (e.g. Debezium)   listing-changes ─► cache
   to the database)                oplog)                                               ─► analytics
                                                                                        ─► notifications
```

The dual-write hole is gone, because there's only one write. If the database committed the change, it's in the log, and the connector will publish it eventually, even if the connector was down when it happened. If the database didn't commit it, there's nothing to publish.

## What a change event looks like

A CDC event carries more than the new row. With Debezium, the most widely used open-source CDC tool, an update looks roughly like this:

```json
{
  "op": "u",
  "before": { "id": 42, "price": 80000, "status": "available" },
  "after":  { "id": 42, "price": 90000, "status": "available" },
  "source": { "table": "listings", "lsn": 24023128, "txId": 5521 },
  "ts_ms": 1764822000000
}
```

`op` says what happened: `c` for create, `u` for update, `d` for delete, and `r` for a row read during a snapshot (more on that below). `before` and `after` let a consumer see *what* changed, not just the result. `source` says exactly where in the log the event came from, which matters when you need to resume or deduplicate.

## Running it: Debezium on Kafka Connect

Debezium runs as a connector inside Kafka Connect, Kafka's framework for moving data in and out. Kafka Connect tracks how far each connector has read and restarts it from there after a crash. A Postgres connector is mostly configuration:

```json
{
  "name": "listings-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "db.internal",
    "database.dbname": "listings",
    "plugin.name": "pgoutput",
    "slot.name": "listings_cdc",
    "table.include.list": "public.listings",
    "topic.prefix": "sne"
  }
}
```

That publishes every change to `public.listings` on the topic `sne.public.listings`.

## Keys, partitions and order

Kafka only guarantees order **within a partition**. Debezium uses the row's primary key as the message key, and Kafka sends every message with the same key to the same partition. So every change to listing 42 arrives in commit order, which fixes the "older price wins" problem from earlier.

What you don't get is order *across* rows. A change to listing 42 and a change to listing 43 can arrive in either order. That's fine for most consumers. If one of yours needs two rows to change together, that's a sign the event should describe the business action ("listing let out") rather than raw rows. Which brings us to the outbox.

## When raw table changes are the wrong events: the outbox

Publishing raw row changes has a cost: your table schema becomes everybody's API. Rename a column, and every consumer breaks. And one business action, say "property let out", may touch three tables, which consumers then have to stitch back together.

The **outbox pattern** fixes both. In the same transaction as the business change, the service inserts a row describing the event into an `outbox` table:

```sql
BEGIN;
UPDATE listings SET status = 'let', price = 90000 WHERE id = 42;
INSERT INTO outbox (aggregate_id, type, payload)
VALUES (42, 'ListingLet', '{"id": 42, "price": 90000}');
COMMIT;
```

```text
 ┌─────────── one database transaction ───────────┐
 │  UPDATE listings ...                           │
 │  INSERT INTO outbox (ListingLet, id 42)        │──► CDC reads outbox ──► Kafka
 └────────────────────────────────────────────────┘
        both rows commit together, or neither does
```

CDC watches only the outbox table. Both rows commit together or neither does, so there's still no dual write. But now the events are designed on purpose, versioned like any other API, and free to stay stable while the tables underneath change. Debezium ships a transform (the outbox event router) that turns outbox rows into clean events on the right topics.

My rule of thumb: **raw CDC for replicating data** (into search, a cache, a warehouse), **the outbox for telling other services something happened**.

## Starting on a table that already has data

A connector that only reads new log entries would miss every row that existed before it started. So CDC tools begin with a **snapshot**:

```text
 1. note the log position (e.g. LSN 0/16B3748)
 2. snapshot: read every row that exists today        ──► events with op "r"
 3. stream: every change after the noted position     ──► events with op "c" / "u" / "d"
 ──────────────────────────────────────────────────────────────────────────────► time
```

Changes made *while* the snapshot runs aren't lost: they're in the log after the noted position, so streaming replays them. A consumer may see the same row twice, once from the snapshot and once from the stream. Which leads to the most important rule for consumers.

## Consumers must be safe to run twice

CDC with Kafka is **at-least-once**. After a crash, a connector or consumer resumes from its last saved position, and anything processed after that point but before the save comes through again. So every consumer has to handle duplicates:

- **Upsert, don't insert.** Write "listing 42 is now 90,000", not "add a row".
- **Ignore stale events.** Keep the log position (or a version number) of the last change you applied per row, and skip anything older.

```python
def apply(event):
    row = event["after"]
    lsn = event["source"]["lsn"]
    search.upsert(id=row["id"], doc=row, only_if_newer_than=lsn)
```

Do that, and duplicates and replays become harmless.

## What bites in production

**The log fills the disk.** Postgres keeps WAL until every replication slot has read it. If the connector stops for a weekend, WAL piles up until the database's disk is full. Alert on how far each slot is behind, not just on whether the connector is running. (MySQL and MongoDB have the opposite problem: if the connector is down longer than the log is kept, it can't resume and needs a new snapshot.)

**Schema changes flow through.** A new column shows up in events straight away. Consumers that reject unknown fields break. Use a schema registry and make additive changes only, or put the outbox between your tables and the world.

**Deletes need care.** A delete event has a `before` and no `after`, followed by a *tombstone* (a key with an empty value), so Kafka's log compaction can eventually drop the key entirely. Consumers have to treat both properly, or deleted listings come back to life in search.

**Everything in the table ends up in Kafka.** CDC copies every column, including the ones nobody should see. Exclude sensitive columns at the connector, and treat the topics with the same access controls as the database.

**Huge transactions arrive all at once.** A bulk update of a million rows is a million events released together when it commits. Consumers need to absorb that without falling over, which is a good reason to size them for bursts, not averages.

## The short version

- Writing to the database and then to Kafka **loses events** when anything fails between the two.
- The database already logs every committed change in order. **CDC reads that log** and publishes it, so the service writes in one place only.
- Kafka keeps order **per key**, so key events by the row (or the business entity).
- Use **raw CDC to replicate data**, and an **outbox for events other services depend on**.
- New connectors **snapshot, then stream** from a noted log position.
- Delivery is **at-least-once**: make every consumer safe to run twice.
- Watch **replication lag and disk**, schema changes, deletes and sensitive columns.

## Further reading

- Joel Teodoro Gómez's [notes on CDC and Kafka](https://github.com/JoelTeoGom/joel-software-notes/tree/main/database-internals/04-cdc-and-kafka), with very good hand-drawn diagrams of this flow, and his notes on the [write-ahead log](https://github.com/JoelTeoGom/joel-software-notes/tree/main/database-internals/01-wal) that CDC reads.
- The [Debezium documentation](https://debezium.io/documentation/), especially the outbox event router.
- My earlier post, [How a Data Pipeline Actually Works](/posts/how-data-pipelines-work/), for where CDC sits in a whole pipeline.
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapter 11 (stream processing).
