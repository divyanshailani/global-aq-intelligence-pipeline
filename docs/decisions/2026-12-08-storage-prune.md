# 2026-12-08: Scheduled retention prune - archive + truncate + reload-retained

## Why
Storage crossed 75% of the 32 GiB Azure cap on Dec 7 (24.08 GiB, 75.26%,
workflow "Final database health check") and was climbing ~+0.2 GiB/day.
Autogrow stays off (owner standing decision, 2026-10-14: prune, never
autogrow/resize). The pipeline has no automatic retention step, so
clean_measurements had accumulated ~114 days vs its 92-day policy and
raw_measurements ~37 days vs 30. Internal 85% warn / Azure read-only at 95%
or <5 GiB free were ~2-3 weeks out. Same recovery pattern as
2026-11-15-storage-reclaim-reload.md.

## Timeline (UTC, Dec 8)
- 04:50: aq-ops resumed (Instabox free plan: one running machine; omp-partner
  stood down by owner for the window).
- 04:55: fence applied - 5 GH workflows disabled (368843447, 302551358,
  375535156, 376145586, 328537223), aq-supervisor.timer stopped,
  /downloads/aq-enrichment/PRUNE_ACTIVE marker set.
- 04:56-05:20: fenced consistent export, per-block counts + sha256 manifests:
  clean 53,041,867 rows (kept 43,302,165 / archived 9,739,702, cutoff
  2026-09-06), raw 24,147,855 (kept 13,018,921 / archived 11,128,934, cutoff
  2026-11-08). Retention policy unchanged: clean 92d, raw 30d.
- 05:25-05:30: backup packaged (28x24MB parts, 659 MB), uploaded to private
  Drive folder "AQ retention prune 2026-12-08 consistent-snapshot PRIVATE"
  (id 1OA85YjtU-DD7aMB82LIvjlVE1r_87li3). Gate 1 PASSED: all 28 parts
  downloaded back and sha256-verified against the box manifest, rebuilt tar
  sha256 matches tar-sha256.txt, gzip integrity OK.
- 05:31-05:32: clean secondary indexes + pkey dropped; TRUNCATE
  raw_measurements, clean_measurements committed (pages released at once).
- 05:32-06:26: clean reload 43,302,165 rows (100k committed batches, ledger
  aq_prune_checkpoint_20261113).
- 06:26-09:22: clean verify - full-row SHA256 multiset per block, ALL 9
  blocks MATCH (0 rows older than cutoff, 0 NULL-datetime kept). Two box
  auto-pauses froze the DB connection mid-verify; first 7 blocks MATCHed in
  the driver run + first retry, final 2 blocks verified with a per-block
  resumable tail script (verify_tail.py, done-file tracking, fresh
  connection per block). No data mismatch at any point - only connection
  casualties.
- 09:43-10:05: raw reload 13,018,921 rows + verify, ALL CHECKS PASSED.
- 10:07-~11:00: clean indexes rebuilt one at a time with CHECKPOINT
  (maintenance_work_mem=1GB): idx_clean_unique (station_id, parameter,
  datetime_utc), PRIMARY KEY (id), idx_clean_station_time, idx_clean_dt,
  idx_clean_parameter. ANALYZE both tables.

## Results
- pg_database_size(indiaaq): 25,859,962,559 B (24.08 GiB) -> 19,578,287,807 B (18.23 GiB)
- Azure storage_percent: 75.26% (Dec 7) -> expect 61% at next metric
- Retention enforced: 0 rows older than cutoffs; row multiset identical to
  the verified backup for every block of both tables.

## Lessons
- Instabox free-plan boxes now pause unpredictably (observed windows of
  200 min then 34 min), and each pause kills long-lived DB connections on
  resume. Long verify passes need per-block resume (done-file + fresh
  connection per block); the whole-table verify in aq_prune_v2.py is not
  resumable and had to restart twice.
- The reload ledger made the destructive side pause-proof; verify was the
  only stage needing a resumable wrapper.

## Follow-ups (not done here)
- Growth is structural (+0.2 GiB/day): this prune recurs in ~4-6 weeks
  unless an automatic retention step is added to the pipeline. That is a
  pipeline behavior change and stays parked pending owner sign-off.
- prune_measurements.py / aq_prune_v2.py verify could gain block-level
  resume to make the next prune pause-proof.
