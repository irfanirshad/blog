---
title: "Ingesting Large Files Without Falling Over"
date: 2026-12-04T05:10:00+05:30
author: Irfan Irshad
cover: /img/large-file-ingestion/cover.jpg
categories:
  - ENG
tags:
  - Data Engineering
  - System Design
  - AWS
  - Distributed Systems
---

A 50 KB upload and an 8 GB upload look like the same feature. They aren't. Here's what changes when the file gets big, and how to build ingestion that survives it.

<!--more-->

<small>*Cover: a container crane at Lyttelton port, photo by [Bernard Spragg](https://commons.wikimedia.org/wiki/File:Container_Crane_Lyttelton._(12807777564).jpg), public domain ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)). A port never unloads a ship in one lift.*</small>

At work, a lot of what I do is moving data into a platform from systems I don't control: connectors that page through source systems within their rate limits, retry when something fails, and back off when the systems downstream are busy. Most of that data arrives in small pieces. Then someone uploads a single file with years of records in it, and every shortcut in the ingestion path shows up at once.

The naive version of "upload a file and import it" works perfectly in a demo. Then a big file kills it in about four different ways. Let's go through them in the order the file meets them.

## 1. Don't send the bytes through your API

The first instinct is an endpoint that accepts the file:

```text
 browser ──── 8 GB ────► API server ──── 8 GB ────► storage
```

Now your API server holds an 8 GB request open for as long as the upload takes, on a connection that will probably time out, behind a load balancer with its own size and time limits. If the connection drops at 90%, the user starts again from zero.

The better design is to **keep the API out of the data path**:

```text
 1. client ──"I want to upload"──► API
 2. client ◄──presigned URL────── API          (a short-lived URL that allows one upload)
 3. client ──file, in parts──────────────────────────────► S3 / object storage
 4.                                    object storage ──"file arrived"──► queue ──► workers
```

The API only hands out a **presigned URL**: a link to object storage that allows one upload, for a short time, without giving the client any credentials. The client uploads straight to storage, using **multipart upload** for big files: S3 takes parts of 5 MB to 5 GB, up to 10,000 of them, and a failed part is retried on its own, so a dropped connection costs one part, not the whole file. When the upload completes, storage emits an event, and the processing starts from a queue.

The API never holds the file's bytes, so a big upload costs it nothing.

## 2. Stream the file; never load it

The next trap is in the worker:

```python
data = s3.get_object(Bucket=bucket, Key=key)["Body"].read()   # the whole file, in memory
rows = list(csv.reader(io.StringIO(data.decode())))           # and a second copy of it
```

On an 8 GB file with a 4 GB worker, that's an out-of-memory crash, and nothing has been saved.

```text
 all at once:        8 GB file ──read()──► worker (4 GB RAM)   ✗ out of memory
 a chunk at a time:  8 GB file ──64 MB──64 MB──64 MB──► worker   steady memory
```

Read it as a stream instead, so memory stays flat however big the file is:

```python
import codecs, csv

def rows(bucket, key):
    body = s3.get_object(Bucket=bucket, Key=key)["Body"]
    yield from csv.DictReader(codecs.getreader("utf-8")(body))

def batches(it, size=5000):
    batch = []
    for row in it:
        batch.append(row)
        if len(batch) == size:
            yield batch
            batch = []
    if batch:
        yield batch
```

Each batch is processed and let go before the next one is read. The worker uses the same memory for a 5 MB file and a 50 GB one.

## 3. Split the work into chunks you can retry

Streaming fixes memory, but one worker reading 8 GB start to finish is slow, and if it dies at row 40 million, starting again from row 1 hurts.

So split the file into **chunks**, and give each chunk its own record:

```text
 chunk 1  ✓ done      ┐
 chunk 2  ✓ done      │                       ┌──► staging (good rows) ──► review, then load
 chunk 3  … running   ├──► worker pool ──► check every row
 chunk 4    waiting   │    (4 at a time)      └──► quarantine (bad rows + why)
 chunk 5    waiting   ┘          │
                                 └──► checkpoints: chunk 1 ✓, chunk 2 ✓
```

A small table is enough to track it:

```sql
CREATE TABLE ingest_chunks (
  file_id    text,
  chunk_no   int,
  byte_start bigint,
  byte_end   bigint,
  status     text,      -- waiting, running, done, failed
  rows_ok    int,
  rows_bad   int,
  attempts   int,
  PRIMARY KEY (file_id, chunk_no)
);
```

If a worker dies, only its chunk goes back to `waiting`. Finished chunks stay finished. Progress is just a count of `done` rows, which also gives the user a real progress bar.

Two details matter here:

- **Chunk boundaries must respect the format.** A byte range cut in the middle of a CSV line splits a row in two. Each worker starts at its byte offset, skips forward to the next newline, and reads past its end offset to finish its last row. Columnar formats like Parquet make this easy: they're already stored in independent row groups.
- **Compressed files can't be split.** A gzip file has to be read from the beginning. Either accept one reader for it, or decompress it once into parts first.

## 4. Make every chunk safe to run twice

Retries mean a chunk will sometimes run twice: a worker finishes the work, then dies before marking the chunk `done`. If loading is "append these rows", the retry duplicates them.

So make loading **idempotent**:

- **Upsert on a natural key** (an order number, a record id), so writing the same row twice leaves one row.
- Or tag every row with `file_id` and `chunk_no`, and make loading a chunk mean *"replace whatever this chunk wrote before"*.

Then a retry is always safe, and "at least once" becomes "exactly once" in effect.

## 5. Bound the parallelism

With chunks, it's tempting to start one worker per chunk. On a big file, that's 2,000 workers hitting the database, or a third-party API, at once. That's how ingestion takes down the system it's feeding.

Run a **fixed pool**, and let it slow down when the systems downstream struggle:

```python
import asyncio

async def ingest(chunks, limit=4):
    sem = asyncio.Semaphore(limit)          # never more than `limit` chunks at once

    async def run(chunk):
        async with sem:
            for attempt in range(5):
                try:
                    return await process(chunk)
                except Throttled:            # the target said "slow down" (e.g. HTTP 429)
                    await asyncio.sleep(min(30, 2 ** attempt))
            raise GaveUp(chunk)

    await asyncio.gather(*(run(c) for c in chunks))
```

When the data comes from an API rather than a file, the same idea applies: page through it within the source's rate limit and back off when it says so. A pipeline that's a little slower and never falls over beats one that's fast until it takes something down.

## 6. Check every row, and don't let one bad row fail the file

Big files are always a bit dirty: a date in the wrong format, a missing required field, a duplicated header halfway down. Failing the whole import for one bad row means nobody ever gets a big file in. Silently skipping bad rows means nobody notices data went missing.

The middle path is a **quarantine**:

- Check each row against the expected schema and rules.
- Good rows go to staging. Bad rows go to a quarantine table **with the reason** ("row 18,442: price is not a number").
- Fail the file only if the bad rate is high enough to mean the whole file is wrong, for example more than 1% of rows. That usually means a wrong file or a changed format, not a few typos.

The user gets back a list of exactly which rows failed and why, fixes them, and re-uploads just those.

## 7. Stage, review, then load

Don't write straight into the live tables. Load into **staging**, check the totals (row counts, sums, a few spot checks against the source), and only then move it into place, ideally in one step, so readers never see half a file.

For data that matters, put a person in that step. On the platform I work on, the data is reviewed before it's marked load-ready. Automation does the heavy lifting, and a human signs off on the result. It sounds slow, but it's far cheaper than unpicking a bad load from live data afterwards.

## 8. Tell the user what happened

Big imports take minutes or hours, so the interface matters:

- Return straight away with an import id, not after the whole import.
- Show real progress from the chunk table: chunks done of total, rows imported, rows quarantined.
- Finish with a report: what loaded, what didn't, and a download of the quarantined rows with reasons.

## The short version

- **Keep big files out of your API:** presigned URLs and multipart uploads straight to object storage.
- **Stream, don't load:** memory should stay flat whatever the file size.
- **Split into chunks with checkpoints**, so a crash costs one chunk, not the whole file.
- **Make every chunk safe to rerun:** upsert, or replace what the chunk wrote before.
- **Bound the parallelism** and back off when the targets push back.
- **Quarantine bad rows with reasons** instead of failing, or silently skipping.
- **Stage, check, review, then load**, and tell the user exactly what happened.

## Further reading

- Joel Teodoro Gómez's [notes on large file ingestion](https://github.com/JoelTeoGom/joel-software-notes/tree/main/system-design/01-large-file-ingestion), with excellent hand-drawn diagrams of the whole path.
- AWS documentation on [multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html) and [presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html).
- My earlier posts: [How a Data Pipeline Actually Works](/posts/how-data-pipelines-work/) and [CDC and Kafka](/posts/cdc-and-kafka/).
