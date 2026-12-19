# Mobilité Montréal: BIXI + weather pipeline

**420-977-VA · AI Development Project · Sprint 2 (Data Engineer)** · Ryan Linder · Instructor: Steve Ataky, Ph.D.

A monthly, idempotent batch pipeline: BIXI trip files and Open-Meteo hourly weather land in **bronze** (raw files + MongoDB Atlas), are mapped to one schema and validated in **silver** (parquet by season/month), and are loaded as marts in **gold** (Neon PostgreSQL). It stops on an unknown file format or a failed quality gate, and writes a drift report between seasons.

- Architecture: `docs/architecture_ryan.svg`
- Design decisions: `docs/design_decisions.md`
- Limitations: `LIMITATIONS.md`
- Executive summary: `docs/executive_summary.md`
- Walkthrough with evidence: `notebooks/pipeline_walkthrough.ipynb`

## Run it from a fresh clone

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # fill DATABASE_URL (Neon) and MONGODB_URI (Atlas); leave empty to run fully local
python -c "from pathlib import Path; from src.storage import gold_engine; c = gold_engine().connect(); c.exec_driver_sql(Path('sql/schema.sql').read_text()); c.commit()"
python -m src.download_bixi --seasons 2021 2023 2024
python -m src.run_pipeline --season 2021
python -m src.run_pipeline --season 2023
python -m src.run_pipeline --season 2024
python -m src.run_pipeline --drift 2021 2023
python -m src.run_pipeline --drift 2023 2024
python -m pytest -q
```

Without credentials, the same code writes to `data/bronze/_mongo_fallback/*.jsonl` and `data/gold.db` (SQLite).

Exit code: `0` = ok, `1` = stopped (schema drift or failed gate), so a scheduler can alert on it.

## Results on real data

| Season | Format | Rides in | Rides out |
|---|---|---|---|
| 2021 | era_b | 5,566,351 | 5,481,219 |
| 2023 | era_c | 11,790,840 | 11,523,690 |
| 2024 | era_c | 13,275,326 | 13,028,484 |

The sample data with planted defects was not shared with the class, so defects were found and counted in the real data instead (12 types, see notebook section 3).

## Changes to the starter code

All marked `# AI-assisted` in the code.

| File | Change | Why |
|---|---|---|
| `src/download_bixi.py` | Read the season year from the file name, not the URL | URLs hold the upload year: "2023" pointed to the 2016 file and 2021 was missing |
| `src/run_pipeline.py` | Also match the season by folder name | 2023/2024 files are named `DonneesOuvertes (1).csv`, with no year |
| `src/silver.py` | Process one month at a time; drop and count rides with no start station | 11.8 M rides ran out of memory; 3,835 rides had no start name or location and failed the gate |
| `src/gold.py` | Load month by month; skip zip records in `ops.schema_registry` | Memory; a list of zip members can't be stored in a table cell |
| `src/drift.py` | Read one month at a time and sample | Loading two full seasons ran out of memory |
| `src/config.py` | Weather for all 12 months | BIXI now runs past November |
| `src/storage.py` | Use `certifi` for Atlas TLS | Python on macOS couldn't verify Atlas' certificate |
| `src/run_pipeline.py` | Download the season if no files are on disk; add `--simulate-drift` | A cloud job starts with an empty disk; the flag proves an unknown header stops the run with exit 1 |

## Deployment: comparison from experience

| | Path A: VM + cron | Path B: Cloud Run Job + Scheduler |
|---|---|---|
| Steps done by hand | Create VM, copy code + `.env` (through an IAP tunnel: port 22 was blocked on my network), install Python + packages, add a cron line | Enable APIs, put 2 secrets in Secret Manager, give the job's service account access, one `gcloud run jobs deploy --source .`, create the Scheduler job |
| Time to redeploy after a code change | Copy the code again and reinstall if `requirements.txt` changed (a few minutes, by hand) | Rerun the same `deploy` command: Cloud Build rebuilds the image (about 4 minutes) |
| What runs (and costs) when nothing is scheduled | The VM runs (and bills) all month, even though the job works about 7 minutes | Nothing. You pay only for the minutes the job runs; the Scheduler job is free at this size |
| Where the secrets live | `.env` on the VM, `chmod 600` | Secret Manager, plugged in as environment variables at run time; never in the image |
| How you know a run failed | The exit code and log file on the VM; nobody is told unless you add alerting | The execution is marked failed (red X) in the console and `gcloud run jobs executions list`; logs are in Cloud Logging |
| What breaks if Python or a library is upgraded on the host | An `apt upgrade` can change Python under the venv and break it | Nothing: the image pins `python:3.12-slim` and the packages; an upgrade is a new build I choose to deploy |

**My pick for a monthly job: Cloud Run.** It only costs money while it runs, the keys stay in Secret Manager, and a failed run shows up right away. A VM is simpler to set up, but it pays rent all month to work for 7 minutes.

### Evidence: Cloud Run (Path B), Dec 19 2026, region `northamerica-northeast1`

| Execution | Started by | What it ran | Result |
|---|---|---|---|
| `mobilite-etl-vhw8t` | me | `--season 2021 --month 6` on an empty disk | exit 0, 399 s. Downloaded the 2021 zip itself; 5,566,351 → 5,481,219 rows (same as on my Mac); 221 days loaded into Neon |
| `mobilite-etl-72s6w` | me | same, plus `--simulate-drift` | exit 1: `PIPELINE STOPPED: fake_new_format.csv: header [...] matches no registered era`. Nothing loaded |
| `mobilite-etl-zg6qz` | Cloud Scheduler's service account | the scheduled command | started by the scheduler (`15 6 1 * *`, America/Toronto) |

The first Scheduler attempt failed with code 7 (permission denied): the service account needed `roles/run.invoker` on the job itself.

Success log (Cloud Logging, no secrets in it):

```
bronze store: MongoDB Atlas
downloading https://cdn.bixi.com/wp-content/uploads/2023/06/Historique-BIXI-2021.zip …
  → 2 files in /app/data/bronze/bixi/2021
silver ← 2021_donnees_ouvertes.csv [era_b] 5,566,351 → 5,481,219 rows; warnings: none
gold store: Neon PostgreSQL
gold: {'gold.daily_rides': 221, 'gold.station_day': 146197, 'gold.hourly_profile': 24, 'gold.weather_daily': 30, 'ops.schema_registry': 4, 'ops.dq_results': 37}
done in 399.2s
Container called exit(0).
```

### Evidence: VM (Path A)

TODO: VM run results go here.

## Personal data

None. BIXI open data and Open-Meteo carry no personal information. If rides came with a user ID, it would fall under Quebec's Law 25: see `LIMITATIONS.md`.

## Contribution

| Member | Work |
|---|---|
| Ryan Linder | Everything (individual submission) |

## AI use disclosure

I used Claude (AI assistant) during this sprint. It explained concepts, diagnosed errors, and wrote the code changes listed above, which are marked `# AI-assisted`. It also drafted the README, decisions, limitations and summary from my answers and results; I reviewed and edited them. I can explain every change.

## Data licences

BIXI Montréal open data, CC BY 4.0 (Ville de Montréal open-data portal). Open-Meteo, CC BY 4.0.
