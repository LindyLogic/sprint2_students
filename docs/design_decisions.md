# Five design decisions

Each decision names the option that was turned down and why. Written from my own answers during the sprint.

| # | Decision | Why | Rejected alternative |
|---|---|---|---|
| 1 | Keep raw files untouched in bronze | The original is always there as a reference. If a cleaning rule turns out wrong, I fix it and re-run without downloading again. | Clean the files and save over them. One wrong rule would destroy the original. |
| 2 | Keep the ~30 million rides as parquet files split by season and month | Too big for MongoDB's free plan (512 MB; 2024 alone is about 770 MB of parquet), and people need summary tables, not every ride. The summaries go to Neon. | Store every ride in MongoDB. It would blow past the free space, and MongoDB is built for semi-structured records, not millions of identical rows. |
| 3 | Stop the run when a file has an unknown header (`SchemaDriftError`) | Skipping the file loses data silently. Guessing the columns gives wrong numbers that look right. Stopping forces a person to register the new format. | Skip unknown files, or guess what the columns mean. |
| 4 | Delete a month before loading it again (delete-insert) | Re-running a month never doubles the data. Tested: 2021 loaded twice and stayed at 221 days. | Append-only loads. One scheduler retry would double the rides with no error. |
| 5 | Clean one month at a time | A full season (11.8 million rides in 2023) ran out of memory on an 8 GB machine. One month at a time peaked at about 2.3 GB. | Load the whole season at once. Simpler code, but it crashes on big seasons. Duplicates are still caught because a duplicate ride has the same start time, so it lands in the same month. |

## Mongo or Postgres: what goes where

- **MongoDB Atlas (bronze):** `file_manifest`, `weather_raw` (the API JSON as received), `pipeline_runs`, `dq_results`, `drift_reports`. Shapes change over time, and it's evidence I may need to re-derive from.
- **Neon PostgreSQL (gold):** fixed, typed, keyed tables that analysts query.
- **Parquet files (silver):** large and columnar, read month by month.
