# Example triage for the synthetic report

## Summary

**Reported** — On Example Board 2.4.1, the reporter saw 3 open tasks after filtering. They expected those 3 in the CSV. They say both exports contained 12 data rows (excluding the header), including all 9 closed task IDs.

**Assumptions** — The reporter suspects a stale cache. The cause is unknown.

**Verification** — No reproduction or tests were run during this triage.

## Missing information

- Was a saved view, search or other filter active alongside **Status → Open**?
- Which browser and operating system versions did you use?

## Suggested reproduction steps

1. As a proposed setup, create a fresh board on 2.4.1 with 3 open and 9 closed tasks. Record their IDs.
2. Select **Status → Open** and check that only the 3 open tasks appear.
3. Click **Export visible rows**. Compare the CSV task IDs with the visible IDs, ignoring the header. Look for any of the 9 closed IDs.

## Test plan

| Proposed check | Pass criterion |
| --- | --- |
| Export with **Open** selected. | The CSV contains exactly the 3 open IDs, each once. |
| Switch to **Closed** and export again. | Only the 9 closed IDs appear, each once. |
| Clear the filter and export. | All 12 IDs appear exactly once. |
