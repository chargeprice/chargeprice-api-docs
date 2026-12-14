# Changelog

From September 2025 on we will summarize changes to the API in this changelog to make it easier for you to track changes.

## 2025-09-25 [Added] Average Price Indicator

New field `is_average_price` in `charge_point_prices` and `tariff_details` to indicate if the price is an average price for the whole network of a CPO or if it is a specific price for a POI.

## 2025-10-30 [Added] New Dimension "parking_minute"

New dimension `parking_minute` added to `v2/tariffs` and `v1/tariff_details` (optionally returned, not added per default) to support parking fees after charging.

## 2025-11-15 [Added] Rate Limit to Open Data API

This [Swiss Open Data API](./api/v1/opendata/charging_prices_switzerland.md) is rate limited to 2 requests per 24 hours per IP address.

## 2025-11-20 [Changed] Access to Swiss Open Data API

The Swiss Open Data API now requires an API key for access. Contact <sales@chargeprice.net> to get access.

## 2025-11-25 [Added] New Field "source_label" to Charging Stations

New field `source_label` added to the `charging_stations` resource to indicate the source of the data.

## 2025-12-09 [Added] Added `is_card_payment` Field to v1/charge_prices Endpoint

New field `is_card_payment` added to the `v1/charge_prices` endpoint to indicate if this price is for card payments at a terminal.

## 2025-12-17 [Added] Occupancy Restrictions for Tariffs

New fields `occupancy_gte` and `occupancy_lt` added to the `tariffs` resource to allow for more granular pricing based on the occupancy of the charging site.

# 2026-01-20 [Added] Photos APIs

New APIs to upload and manage photos of charging stations
- `POST /v1/photos` to upload photos
- `DELETE /v1/photos/:photo_id` to delete a photo
- `GET /v1/charging_stations/:charging_station_id/photos` to get photo metadata

# 2026-01-21 [Added] Priority Field in User Feedback

# 2026-01-28 [Added] Max. power filter for Charging Stations API

[Charging Stations](./api/v1/charging_stations/index.md) can now be filtered by maximum power level, next to minimum power.

# 2026-05-15 [Added] New Field "vehicle_brands" to [Tariffs V1](./api/v1/tariffs/index.md)

# 2026-06-05 [Added] New Field "is_secondary_tariff" to [Tariffs](./api/v1/tariffs/index.md) and [Tariff Details](./api/v1/tariff_details/index.md)

# 2026-06-08 [Added] [New API to upsert CRM devices for push notifications](./api/v1/crm/devices/upsert.md)

# 2026-07-15 [Added] New API [CPOs](./api/v1/companies/cpos/index.md)

# 2026-08-17 [Added] New facility types and facility details to [Charging Stations](./api/v1/charging_stations/show.md) and [Enums](./api/enums.md)

# 2026-10-12 [Added] New fields to [User Feedback API](./api/v1/user_feedback/create.md)

# 2026-11-30 [Added] New parameter "availability" to [Charging Stations Index](./api/v1/charging_stations/index.md)

# 2026-12-11 [Added] Attachments for [User Feedback](./api/v1/user_feedback/create.md#attachments)

Images (JPEG, PNG) and PDFs can now be attached to user feedback. Upload them via the new [User Feedback Attachments API](./api/v1/user_feedback_attachments/create.md) and reference them in the `attachments` relationship (max. 3 per feedback).

Both User Feedback APIs are now rate limited to 10 requests per minute per IP address.

# 2026-12-14 [Added] Parking time based charging in [Charge Prices](./api/v1/charge_prices/index.md#charging-mode)

New request parameter `options.charging_mode` (`battery_target` (default) or `parking_time`). With `parking_time`, `options.duration` is the total parking time and the response returns the new fields `charge_points.idle_duration` and `charge_points.parking_time_battery_limit`. `charge_points.duration` contains the charging time only, without idle time.
