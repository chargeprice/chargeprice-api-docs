
# Charge Point Utilization Export

This document describes the data format of the monthly charge point utilization export in the CSV format.

The export shows how much each charge point (EVSE) was used during a calendar month: as an overall
monthly figure and as a typical week, broken down by weekday and hour of the day.

It is not available via the API and is delivered once a month, after the month has ended.

## Files

Every month and country (= market) consists of two files, which are linked by the `EVSE ID`:

| File        | Rows                                       | Use it if you need                                                    |
|-------------|--------------------------------------------|-----------------------------------------------------------------------|
| EVSEs       | One row per EVSE                           | Only the monthly totals per EVSE (utilization, sessions, energy, ...) |
| Hourly      | One row per EVSE, weekday and hour of day  | The utilization pattern over the week, e.g. peak hours                |

The EVSE data (location, operator, power, ...) is only contained in the EVSEs file and not repeated in the
hourly file to keep it small. To get the EVSE data for an hourly row, join both files on `EVSE ID`.

Format of all files:
- gzip compressed CSV
- UTF-8, comma-separated, the first row contains the column names
- Decimal separator is a dot (`.`)
- Empty values mean that the value is unknown (see the description of the columns)

## Definitions

The utilization is derived from the real-time status of the charge points.

| Term     | Definition                                                                                                                                                                                                 |
|----------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Observed | Time in which the status of the EVSE was known: `available`, `charging`, `reserved` or `blocked`. Time with an unknown status or while the EVSE was out of order or inoperative is *not* observed (data gap). |
| Occupied | Time in which the EVSE was `charging`. A charging status that lasts longer than 24 hours is considered stuck: only the first 24 hours count as occupied, the rest is not observed.                          |
| Utilization | Occupied time divided by observed time. Data gaps therefore don't lower the utilization.                                                                                                                |
| Started Session | A period of uninterrupted `charging` status. It is counted in the hour in which it started.                                                                                                        |
| Successful Session | A started session that lasted at least 3 minutes (shorter ones are most likely failed starts) and isn't stuck (see Occupied).                                                                  |

**Always check the observed time when interpreting the utilization:** 0% utilization of an hour that was
observed for 4 hours is meaningful, 0% of an hour that was observed for 2 minutes is not.

## EVSEs File

One row per EVSE with the totals of the whole month.

| Name                          | Type    | Example                              | Description                                                                                                                                                                                                                                        |
|-------------------------------|---------|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| EVSE ID                       | String  | AT\*VER\*E1                          | EMI3 EVSE ID of the charge point. Unique within a file.                                                                                                                                                                                            |
| Country                       | String  | AT                                   | ISO 3166 country code, derived from the EVSE ID.                                                                                                                                                                                                   |
| Longitude                     | Float   | 16.37                                | Longitude component of the location. Empty if the charging station is unknown.                                                                                                                                                                     |
| Latitude                      | Float   | 48.2                                 | Latitude component of the location. Empty if the charging station is unknown.                                                                                                                                                                      |
| EVSE Operator ID              | String  | AT\*VER                              | EMI3 Party ID (Country and Party ID part of the EVSE ID).                                                                                                                                                                                          |
| CPO ID                        | String  | 96bfecee-bf97-4ffb-af39-b66e1593e7ab | Chargeprice Internal ID of the CPO. Can be used to group all EVSEs of a specific CPO, because the EVSE Operator ID is not unique per CPO. Same ID as in the [Charging Stations Export](./charging_stations.md). Empty if the CPO is unknown.          |
| Power (kW)                    | Float   | 150.0                                | Max. power of the charge point. Empty if unknown.                                                                                                                                                                                                  |
| Power Group                   | String  | hpc                                  | `ac`: AC charge point, `dc`: DC charge point below 150 kW, `hpc`: DC charge point with at least 150 kW. Empty if the power is unknown.                                                                                                              |
| Month                         | String  | 2026-11                              | Month of the data (`YYYY-MM`).                                                                                                                                                                                                                     |
| Estimated kWh per Month       | Float   | 245.5                                | Estimated energy charged in the month: occupied hours x an average charging power of 7 kW (`ac`), 35 kW (`dc`) or 60 kW (`hpc`), at most the power of the charge point. This is a rough estimate, not a measured value. Empty if the power is unknown. |
| Utilization per Month (%)     | Float   | 10.0                                 | Occupied time of the month divided by observed time of the month, in percent (0 - 100). Empty if the EVSE was never observed.                                                                                                                      |
| Occupied Hours per Month      | Float   | 72.5                                 | Total occupied time of the month in hours.                                                                                                                                                                                                         |
| Started Sessions per Month    | Integer | 41                                   | Number of started sessions in the month.                                                                                                                                                                                                           |
| Successful Sessions per Month | Integer | 38                                   | Number of successful sessions in the month.                                                                                                                                                                                                        |

## Hourly File

One row per EVSE, weekday and hour of the day: up to 168 rows (7 days x 24 hours) per EVSE.
Hours that were never observed in the month are left out.

Every row contains the sum of **all occurrences of that weekday in the month**. Example: the row with
Weekday `mon` and Hour of Day `9` of November 2026 contains the data of 09:00 - 10:00 of all
5 Mondays in November 2026. If all of them were observed completely, Observed (s) is 5 x 3,600 = 18,000.

| Name                | Type    | Example   | Description                                                                                                                      |
|---------------------|---------|-----------|----------------------------------------------------------------------------------------------------------------------------------|
| EVSE ID             | String  | AT\*VER\*E1 | EMI3 EVSE ID of the charge point. Use it to look up the EVSE in the EVSEs file.                                              |
| Weekday             | String  | mon       | `mon`, `tue`, `wed`, `thu`, `fri`, `sat` or `sun`.                                                                               |
| Hour of Day         | Integer | 9         | Hour of the day (0 - 23) in the **local time of the country**, e.g. `9` = 09:00 - 10:00. Daylight saving time is considered.  |
| Utilization (%)     | Float   | 12.5      | Occupied (s) divided by Observed (s), in percent (0 - 100).                                                                      |
| Occupied (s)        | Integer | 1800      | Occupied time in seconds.                                                                                                        |
| Observed (s)        | Integer | 14400     | Observed time in seconds. At most the number of occurrences of the weekday in the month x 3,600.                                 |
| Started Sessions    | Integer | 3         | Number of sessions started in this hour.                                                                                         |
| Successful Sessions | Integer | 2         | Number of successful sessions started in this hour.                                                                              |

### Example

EVSE `AT*VER*E1` in October 2026 (4 Mondays): on Mondays between 09:00 and 10:00 it was observed for 4 hours
(14,400 s) and charging for 30 minutes (1,800 s) in 3 sessions, of which 2 were successful. Between 10:00 and
11:00 it was observed for 1 hour only (data gap on the other Mondays) and wasn't used:

EVSEs file:

| EVSE ID   | Country | Longitude | Latitude | EVSE Operator ID | CPO ID | Power (kW) | Power Group | Month   | Estimated kWh per Month | Utilization per Month (%) | Occupied Hours per Month | Started Sessions per Month | Successful Sessions per Month |
|-----------|---------|-----------|----------|------------------|--------|------------|-------------|---------|-------------------------|---------------------------|--------------------------|----------------------------|-------------------------------|
| AT\*VER\*E1 | AT    | 16.37     | 48.2     | AT\*VER          | cpo-1  | 11.0       | ac          | 2026-10 | 3.5                     | 10.0                      | 0.5                      | 3                          | 2                             |

Hourly file:

| EVSE ID   | Weekday | Hour of Day | Utilization (%) | Occupied (s) | Observed (s) | Started Sessions | Successful Sessions |
|-----------|---------|-------------|-----------------|--------------|--------------|------------------|---------------------|
| AT\*VER\*E1 | mon    | 9          | 12.5            | 1800         | 14400        | 3                | 2                   |
| AT\*VER\*E1 | mon    | 10         | 0.0             | 0            | 3600         | 0                | 0                   |

### Aggregating

Don't average the `Utilization (%)` of several rows, as hours with little observed time would get the same
weight as fully observed hours. Sum up `Occupied (s)` and `Observed (s)` instead and divide them, e.g. the
utilization of all Mondays between 09:00 and 11:00 in the example above is
(1,800 + 0) / (14,400 + 3,600) = 10%.
