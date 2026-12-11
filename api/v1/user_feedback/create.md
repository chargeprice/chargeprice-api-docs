# POST /v1/user_feedback

Send different kinds of user feedback to the Chargeprice Team.

This API follows the https://jsonapi.org specification.

## Headers

* `API-Key: <your_api_key>` (contact sales@chargeprice.net to get access)
* `Content-Type: application/json`

## Authorization Group

`WriteUserFeedback`

## Rate Limit

Max. 10 requests per minute per IP address.

## Request

The following types of feedback can be sent:

* `other_feedback`
* `missing_price`
* `missing_station`
* `missing_vehicle`
* `wrong_price`

All of these types have the following generic and required attributes. In
brackets the max. length of the string.

* `notes` (1000): Any text that the user can let us know.
* `email` (100): Email of the user, if he wants to get a response. Optional, but
  at least an empty string needs to be provided.
* `context` (500): Any text that gives more context of the current state of the
  app. e.g. Language, selected car model, selected battery state...
* `language` (2): ISO-639-1 language code (e.g. en, de, nl, fr)
* `priority`: (enum). Allowed values: `normal`, `high`, `critical`. Default is `normal`.
* `user_products`: (array of enum). Allowed values: `mobile_premium`.

### Attributes per type

Unless stated otherwise, attributes are of type `string`. Required attributes
must be present but can have an empty value. In brackets the max. length of the
string.

* `other_feedback`: No extra attributes
* `missing_price`
  * `tariff` (100, required): Name of the EMP + tariff, to which the price belongs to
  * `cpo` (200, required): Name of the CPO where the price is displayed
  * `price` (100, required): Price per kWh/minute etc.
  * `price_segments` (array of [Price Segment](#price-segment), optional, max. 50 items):
    Structured version of `price`
  * `charging_station_id` (100, optional): ID of the Chargeprice charging station
  * `tariff_id` (100, optional): ID of the Chargeprice tariff
  * `is_direct_payment` (boolean, optional): Whether the price is an ad-hoc / direct payment price
  * `plug` (string, optional): Plug the price applies to. [See supported values](../../enums.md#plugs)
  * `power` (number, optional): Power in kW the price applies to
  * `poi_link` (200, optional, deprecated): Use `charging_station_id` instead.
    Link to `chargeprice.app?poi_id=..&poi_source=...`. The `poi_id` is used as
    `charging_station_id` if `poi_source` is `chargeprice` (or missing). Ignored
    if `charging_station_id` is given.
* `missing_station`
  * `location` (200, required): Where the station is located. Either address or
    coordinates.
  * `cpo` (200, required): Operator name of the station.
  * `cpo_id` (100, optional): ID of the Chargeprice operator
  * `latitude` (number, optional): Latitude of the station, e.g. `48.2082`
  * `longitude` (number, optional): Longitude of the station, e.g. `16.3738`
  * `charge_points` (array, optional, max. 50 items): Charge points of the station
    * `plug` (string, required): [See supported values](../../enums.md#plugs)
    * `power` (number, required): Power in kW
    * `count` (integer, required): Number of charge points with this plug and power
* `missing_vehicle`
  * `brand` (100, required): Car brand (e.g. Tesla)
  * `model` (100, required): Car model (e.g. Model 3)
* `wrong_price`
  * `tariff` (100, required): Name of the EMP + tariff, to which the price belongs to
  * `cpo` (200, required): Name of the CPO where the price is displayed
  * `displayed_price` (500, required): Price displayed in the app.
  * `actual_price` (500, required): Either total price or price per kWh/minute. Whatever
    the user has at hand.
  * `displayed_price_segments` (array of [Price Segment](#price-segment), optional, max. 50 items):
    Structured version of `displayed_price`
  * `actual_price_segments` (array of [Price Segment](#price-segment), optional, max. 50 items):
    Structured version of `actual_price`
  * `charging_station_id` (100, optional): ID of the Chargeprice charging station
  * `tariff_id` (100, optional): ID of the Chargeprice tariff
  * `plug` (string, optional): Plug the price applies to. [See supported values](../../enums.md#plugs)
  * `power` (number, optional): Power in kW the price applies to
  * `poi_link` (200, optional, deprecated): Same as for `missing_price`.

### Attachments

Every type of feedback can have up to 3 files (JPEG, PNG or PDF) attached, e.g.
a photo of the price display or an invoice. Upload each file first with
[POST /v1/user_feedback_attachments](../user_feedback_attachments/create.md)
and reference the returned IDs in the `attachments` relationship:

```json
"relationships": {
  "attachments": {
    "data": [
      { "type": "user_feedback_attachment", "id": "8a1c3b6e-2f4d-4e7a-9b1c-5d6e7f8a9b0c" }
    ]
  }
}
```

An attachment can only be used once and only with the same API key it was
uploaded with. Otherwise a `400 Bad Request` is returned.

### Price Segment

Describes one part of a price, similar to `restricted_segments` of the
[Tariff Details API](../tariff_details/index.md).

* `dimension` (string, required): Either `minute` (while charging),
  `parking_minute` (after charging), `kwh` or `session`
* `price` (number, required): The price per dimension, e.g. `0.39`
* `range_gte` (integer, optional): From which dimension value the price
  applies, e.g. from 60 minutes on.
* `range_lt` (integer, optional): Until which dimension value the price
  applies, e.g. until 120 minutes.
* `currency` (3, optional): ISO 4217 currency code, e.g. `EUR`
* `time_of_day_start` (integer, optional): Time of day when this segment starts
  to match. In minutes since midnight, e.g. `720` for 12:00.
* `time_of_day_end` (integer, optional): Time of day when this segment stops to
  match. In minutes since midnight.

## Example

### Request

```http
POST http://example-base-url.com/v1/user_feedback
Content-Type: application/json
Api-Key: my-secret-key

{
  "data": {
    "type": "other_feedback",
    "attributes": {
      "email": "test@test.at",
      "context": "FR, Tesla Model 3, 20-80%",
      "notes": "Hello Chargeprice!",
      "language": "en"
    }
  }
}

```

### Request with Attachments

```http
POST http://example-base-url.com/v1/user_feedback
Content-Type: application/json
Api-Key: my-secret-key

{
  "data": {
    "type": "wrong_price",
    "attributes": {
      "email": "test@test.at",
      "context": "FR, Tesla Model 3, 20-80%",
      "notes": "See the attached invoice",
      "language": "en",
      "tariff": "Shell Recharge",
      "cpo": "IONITY",
      "displayed_price": "0.59 €/kWh",
      "actual_price": "0.69 €/kWh"
    },
    "relationships": {
      "attachments": {
        "data": [
          { "type": "user_feedback_attachment", "id": "8a1c3b6e-2f4d-4e7a-9b1c-5d6e7f8a9b0c" }
        ]
      }
    }
  }
}
```

### Response

##### 204 No Content

Empty response.

##### 400 Bad Request

Client provided invalid request body, e.g. an unknown or already used attachment.

```json
{
  "errors": [
    {
      "status": "400",
      "code": "BAD_REQUEST",
      "title": "..."
    }
  ]
}
```

##### 403 Forbidden

* API-Key is missing
* API-Key is invalid
* API-Key not authorized to perform action

```json
{
  "errors": [
    {
      "status": "403",
      "code": "FORBIDDEN",
      "title": "api_key missing"
    }
  ]
}
```

##### 429 Too Many Requests

More than 10 requests per minute from the same IP address.

```json
{
  "errors": [
    {
      "status": "429",
      "code": "TOO_MANY_REQUESTS",
      "title": "Too many feedback requests from your IP address. Please try again in a minute."
    }
  ]
}
```

##### 500 Internal Server Error

An unexpected error happened.

```json
{
  "errors": [
    {
      "status": "500",
      "code": "INTERNAL_SERVER_ERROR",
      "title": "some error"
    }
  ]
}
```