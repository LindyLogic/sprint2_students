# LIMITATIONS

What the gold tables cannot tell you, and what I would ask for to fix it.

| Limitation | Why | What I'd ask BIXI or the City for |
|---|---|---|
| No member share after 2021 | BIXI removed the member column in 2022. `member_share` is left NULL, never 0, because 0 would mean "no members". BIXI's own reports say memberships grew. | The member flag back. It shows whether growth comes from regular riders or one-time users. |
| Stations can't be followed across 2022 | 2021 uses station codes (`code:...`), 2022+ uses names (`name:...`). The same station looks like two, so the station-mix PSI of 1.77 between 2021 and 2023 is mostly this, not a change in behaviour. | A stable station ID in every file. |
| Whole-year comparisons are misleading | 2024 includes winter; 2023 data starts April 12. Mean rides per day look 18% lower in 2024, but on the same dates (Apr 12 – Dec 31) 2024 is about 10% higher. | Nothing: always compare the same dates. |
| No bike type | Files don't say regular bike or e-bike, so I can't tell whether shorter 2024 rides come from e-bikes. | A bike type / e-bike flag. |
| No ride ID | Duplicates are found by hashing start time, end time and stations. Two real rides with identical values would be merged. | A native ride ID. |
| Undocked rides | 65,933 rides in 2023 and 72,443 in 2024 have no end station. They count as departures but not arrivals. | A reason code (broken, stolen, picked up). |
| Weather is one point | Open-Meteo is fetched for one coordinate in central Montréal, not per borough. | Fine for daily totals; per-borough weather for station-level work. |
| Real data, not the sample | The sample with planted defects was not shared, so defects were found and counted in real data (see notebook section 3). | — |

## Personal data

BIXI open data holds no personal data, and the weather holds none. If rides ever came with a user ID, it would be personal information under Quebec's Law 25: I would hash or drop the ID in bronze before anything else, restrict access, and keep only aggregates in gold.
