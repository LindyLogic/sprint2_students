# Executive summary: BIXI + weather pipeline

**For:** the City of Montréal mobility director · **From:** Ryan Linder, Studio Mobilité · **December 2026**

## What the platform delivers every month

On the 1st of each month, one scheduled job downloads BIXI's trip data and Montréal's hourly weather, cleans it, and refreshes four tables in PostgreSQL: rides per day with the weather, rides per hour, rides per station per day, and daily weather. Nobody opens a CSV by hand.

It currently holds three real seasons:

| Season | Rides received | Rides kept | Busiest day |
|---|---|---|---|
| 2021 | 5,566,351 | 5,481,219 | Aug 27 (38,472) |
| 2023 | 11,790,840 | 11,523,690 | Sep 15 (70,714) |
| 2024 | 13,275,326 | 13,028,484 | Jul 4 (78,295) |

About 2% of rides are removed each season, and every removal is counted: rides under 1 minute or over 2 hours, rides with no start station, duplicates, and rides in the repeated hour when clocks go back.

## What it watches

- **File format changes.** BIXI has used three formats since 2014. A fourth would stop the run with a clear error instead of producing wrong numbers.
- **Quality gates.** Impossible durations or locations outside Montréal stop the run.
- **Drift between seasons.** Ride length (median about 10.5 minutes) and the 5 PM peak have stayed stable. Ridership per day grew 76% from 2021 to 2023, and about 10% from 2023 to 2024 on the same dates.

## What it cannot yet answer

- **Members vs occasional riders after 2021.** BIXI stopped publishing the flag.
- **One station across years.** Station codes became names in 2022.
- **E-bike vs regular bike.** Not in the files.

## Data to request from BIXI

1. The member flag
2. A stable station ID
3. Bike type
4. A native ride ID

Sources: BIXI Montréal open data (CC BY 4.0) and Open-Meteo (CC BY 4.0). Neither contains personal data.
