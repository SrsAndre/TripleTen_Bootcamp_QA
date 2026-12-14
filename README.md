# Taxi App: Log Analysis in the Console and SQL Queries

Command-line log investigation and SQL data verification for a taxi application. This is Project 6 (Sprint 6) of the TripleTen QA Engineer bootcamp.

## Overview

QA engineers often need to dig into server logs and check data in the database. In this project I played that role for a taxi app in two parts:

1. **Console (Linux):** search server logs for requests from a given IP range, then isolate the `400` and `500` errors from the day a bug occurred.
2. **Database (PostgreSQL):** verify the fleet size, find companies with too few cars, check the data behind the ride-price coefficient, and count trips per company.

Everything was done on remote training servers, and the results were written up in a Google Doc.

## Part 1: Console

### Task 1: Find requests from an IP range

The developers needed every request sent from an address starting with `233.201.` in the December 2019 logs, without knowing which day the bug happened.

```bash
grep -rh '233\.201\.' logs/2019/12
```

`-r` searches every file in the directory recursively, and `-h` hides file names so only the log lines are printed.

**Result:** 2 matching requests:

```
233.201.188.154 - - [18/12/2019:21:46:01 +0000] "DELETE /events HTTP/1.1" 403 3971
233.201.182.9 - - [21/12/2019:21:56:20 +0000] "PATCH /users HTTP/1.1" 400 4118
```

### Task 2: Extract the errors from the day of the bug

A bug was active on 30/12/2019, producing `400` and `500` errors. The task was to save that day's logs to one file and split them by error code.

Target structure:

```
~/bug1/
├── main.txt
└── events/
    ├── 400.txt
    └── 500.txt
```

```bash
# create the directories
mkdir -p ~/bug1/events

# collect all of the day's requests into main.txt
grep -rhF '[30/12/2019:' ~/logs/2019/12 > ~/bug1/main.txt

# split by status code (field 9 of each log line)
awk '$9 == 400' ~/bug1/main.txt > ~/bug1/events/400.txt
awk '$9 == 500' ~/bug1/main.txt > ~/bug1/events/500.txt
```

**Result for `400.txt`:** 172 lines. The errors fall between 21:35 and 22:12.

```
80.57.170.51 - - [30/12/2019:21:35:12 +0000] "DELETE /users HTTP/1.1" 400 3623
204.235.176.118 - - [30/12/2019:21:35:13 +0000] "POST /users HTTP/1.1" 400 4704
82.95.203.67 - - [30/12/2019:21:35:19 +0000] "DELETE /lists HTTP/1.1" 400 3737
...
203.106.235.105 - - [30/12/2019:22:12:38 +0000] "DELETE /events HTTP/1.1" 400 4158
18.211.28.150 - - [30/12/2019:22:12:40 +0000] "DELETE /collectors HTTP/1.1" 400 2212
229.16.123.45 - - [30/12/2019:22:12:54 +0000] "GET /auth HTTP/1.1" 400 2397
```

**Result for `500.txt`** (first and last lines):

```
64.250.112.189 - - [30/12/2019:21:35:13 +0000] "PUT /parsers HTTP/1.1" 500 4639
193.253.101.180 - - [30/12/2019:21:35:31 +0000] "PATCH /alerts HTTP/1.1" 500 2944
197.106.117.194 - - [30/12/2019:21:35:31 +0000] "PATCH /parsers HTTP/1.1" 500 3519
...
207.6.210.203 - - [30/12/2019:22:12:37 +0000] "PATCH /events HTTP/1.1" 500 4298
33.13.118.148 - - [30/12/2019:22:12:38 +0000] "PUT /alerts HTTP/1.1" 500 4711
107.188.33.199 - - [30/12/2019:22:12:59 +0000] "POST /parsers HTTP/1.1" 500 2833
```

## Part 2: Database

### Data model

The database holds Chicago taxi trips (PostgreSQL, database `chicago_taxi`).

| Table | Columns |
|---|---|
| `neighborhoods` | `neighborhood_id`, `name` |
| `cabs` | `cab_id`, `vehicle_id`, `company_name` |
| `trips` | `trip_id`, `cab_id`, `start_ts`, `end_ts`, `duration_seconds`, `distance_miles`, `pickup_location_id`, `dropoff_location_id` |
| `weather_records` | `record_id`, `ts`, `temperature`, `description` |

There is no direct relation between `trips` and `weather_records`; they can be linked through `trips.start_ts` and `weather_records.ts`.

### Task 1: How many cars were really on the road?

The plan was 10,550 vehicles, but users complained about a lack of cars. A car can belong to different companies, so I counted unique vehicle IDs.

```sql
SELECT COUNT(DISTINCT vehicle_id) AS total_carros
FROM cabs;
```

**Result: 5,500 cars**, about 52% of the planned 10,550.

### Task 2: Companies with fewer than 100 cars

```sql
SELECT
    COUNT(*) AS cnt,
    company_name
FROM cabs
GROUP BY company_name
HAVING COUNT(*) < 100
ORDER BY cnt DESC;
```

**Result:** 38 companies have fewer than 100 cars. The largest of them:

| cnt | company_name |
|---|---|
| 97 | Nova Taxi Affiliation Llc |
| 89 | Patriot Taxi Dba Peace Taxi Associat |
| 85 | Blue Diamond |
| 81 | Checker Taxi Affiliation |
| 80 | Chicago Medallion Management |
| ... | ... |

At the bottom of the list are 16 companies that each have a single car. `HAVING` is used because the filter applies to an aggregate (`COUNT`), which `WHERE` cannot do.

### Task 3: Checking the weather-based price coefficient

The ride-price coefficient is 1 in good weather and 2 when it rains or storms. The team suspected an error in the calculation, so I built a data sample for 5 November 2017 that the developers can compare with the logs.

```sql
SELECT
    ts,
    CASE
        WHEN description ILIKE '%rain%'
          OR description ILIKE '%storm%'
        THEN 'Bad'
        ELSE 'Good'
    END AS weather_conditions
FROM weather_records
WHERE ts >= '2017-11-05 00:00:00'
  AND ts <  '2017-11-06 00:00:00'
ORDER BY ts;
```

**Result:** 24 hourly rows, 16 `Good` and 8 `Bad`. The bad hours were 01:00, 04:00, 05:00, 14:00, 16:00, 18:00, 19:00 and 20:00.

The time filter uses `>= start` and `< next day` instead of `BETWEEN`. This includes every record in the day without risking the loss of rows between `23:59:59` and midnight.

### Task 4: Trips per company on 15 and 16 November 2017

After a software update, taxi companies said their profit did not match the app's data. The development team suspected a problem with the trip counts.

```sql
SELECT
    c.company_name,
    COUNT(t.trip_id) AS trips_amount
FROM cabs AS c
INNER JOIN trips AS t
    ON c.cab_id = t.cab_id
WHERE t.start_ts >= '2017-11-15 00:00:00'
  AND t.start_ts <  '2017-11-17 00:00:00'
GROUP BY c.company_name
ORDER BY trips_amount DESC;
```

**Result:** 64 companies. The top five:

| company_name | trips_amount |
|---|---|
| Flash Cab | 19,558 |
| Taxi Affiliation Services | 11,422 |
| Medallion Leasin | 10,367 |
| Yellow Cab | 9,888 |
| Taxi Affiliation Service Yellow | 9,299 |

The smallest operators had only a handful of trips, such as 2 for `3556 - 36214 RC Andrews Cab`.

## Skills demonstrated

- **Linux console:** `grep` (recursive and fixed-string search), `awk` field filtering, output redirection, directory creation, and connecting to a remote server over SSH
- **Log analysis:** reading HTTP access logs and isolating errors by status code and date
- **SQL (PostgreSQL):** `COUNT(DISTINCT)`, `GROUP BY`, `HAVING`, `ORDER BY`, `CASE`, `ILIKE`, `INNER JOIN`, and half-open date ranges
- **QA mindset:** using logs and queries to confirm or rule out a bug hypothesis for the development team

## Tools

- Linux terminal (WSL), SSH
- PostgreSQL (`psql`)
- Google Docs for the write-up

## Author

**André Martins**: QA Engineer bootcamp graduate, TripleTen
