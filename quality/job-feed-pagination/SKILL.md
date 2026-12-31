---
name: job-feed-pagination
description: Test a job feed for duplicate IDs, repeated cursors and premature stops across pages.
license: MIT
version: "1.0"
---

# Test job feed pagination

## Overview

Use when a job board repeats cards or the Load more button stops early. Start with a small page size so the test crosses a page boundary.

## Instructions

Use Node.js 22 or newer.

Save as `check.mjs` and run `node check.mjs`. This reads up to three pages from the public US sample provided by The [Jobs API](https://thejobsapi.com/docs#us-preview). It needs no key.

```js
import assert from 'node:assert/strict'

const ids = new Set()
const cursors = new Set()
const url = new URL('https://api.thejobsapi.com/v1/demo/jobs?limit=3')
for (let page = 1; page <= 3; page++) {
  const res = await fetch(url, { signal: AbortSignal.timeout(10000) })
  assert.ok(res.ok, 'HTTP ' + res.status)
  const { jobs, next_cursor: cursor } = await res.json()
  assert.ok(Array.isArray(jobs) && jobs.length <= 3)
  for (const job of jobs) {
    assert.ok(job.id != null && job.id !== '')
    assert.ok(!ids.has(job.id), 'Duplicate ID on page ' + page)
    ids.add(job.id)
  }
  console.log({ page, count: jobs.length, unique: ids.size })
  if (!cursor) {
    console.log('End of feed on page', page)
    break
  }
  assert.equal(typeof cursor, 'string')
  assert.ok(!cursors.has(cursor), 'Repeated cursor on page ' + page)
  cursors.add(cursor)
  url.searchParams.set('cursor', cursor)
}
```

## Examples and diagnosis

1. Keep filters fixed and pass each cursor through URLSearchParams once. If the sample works and the app repeats page one, compare the outgoing query keys and check whether the cache key includes the cursor.
2. If the feed ends on page one, report that the page transition is untested. Use a fixture with a short first page and a nonempty cursor. The client should still fetch page two.
3. Change the city while page two is loading. Reset the cursor and ignore late responses for the old city. Confirm the new list contains only results for the new query.
4. Report the first failing page and observed counts. Three successful pages only cover that window. The sample can refresh between runs, so pin a fixture for CI.
