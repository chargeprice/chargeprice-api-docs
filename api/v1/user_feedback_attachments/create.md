# POST /v1/user_feedback_attachments

Upload a file (image or PDF) which can then be attached to a
[User Feedback](../user_feedback/create.md), e.g. a screenshot of the price
displayed at the charging station or an invoice.

Attaching files is a two-step process:

1. Upload each file with this endpoint. The response contains the `id` of the
   attachment.
2. Reference the attachments in the `attachments` relationship when
   [creating the user feedback](../user_feedback/create.md#attachments).

Attachments which are not referenced by a user feedback within 3 days are
deleted.

This API follows the https://jsonapi.org specification.

## Headers

* `API-Key: <your_api_key>` (contact sales@chargeprice.net to get access)
* `Content-Type: multipart/form-data`

## Authorization Group

`WriteUserFeedback`

## Rate Limit

Max. 10 requests per minute per IP address.

## Request

This request is a multipart/form-data request with a single part:

* `file`: The binary file to be uploaded. The original file name is kept.

One file can be uploaded per request. To attach multiple files, send one
request per file.

### File Requirements

* Maximum file size: 10 MB
* Accepted file formats: JPEG, PNG, PDF. The format is detected from the file
  content, not from the file name or the content type of the part. Other formats
  (e.g. HEIC, WebP) are rejected and need to be converted on the client side.
* Max. 3 attachments per user feedback

## Response Body

Returns a `user_feedback_attachment` resource with the following attributes:

| **Name**     | **Type** | **Example**       | **Description**                                                                                         |
|--------------|----------|-------------------|---------------------------------------------------------------------------------------------------------|
| file_name    | String   | "invoice.pdf"     | Sanitized original file name. The extension always matches the detected format.                         |
| content_type | String   | "application/pdf" | Detected format. One of `image/jpeg`, `image/png`, `application/pdf`                                    |
| size         | Integer  | 183456            | File size in bytes                                                                                      |
| created_at   | Integer  | 1765443600000     | Timestamp of the upload in milliseconds                                                                 |

## Example

### Request

```http
POST http://example-base-url.com/v1/user_feedback_attachments
Content-Type: multipart/form-data
Api-Key: my-secret-key

file: (binary file)
```

From a browser:

```html
<input type="file" accept="image/jpeg,image/png,application/pdf">
```

```js
const formData = new FormData();
formData.append("file", fileInput.files[0]);

const response = await fetch("https://api.chargeprice.app/v1/user_feedback_attachments", {
  method: "POST",
  headers: { "API-Key": "my-secret-key" }, // don't set Content-Type, the browser adds the multipart boundary
  body: formData
});
const attachmentId = (await response.json()).data.id;
```

### Response

##### 201 Created

```json
{
  "data": {
    "id": "8a1c3b6e-2f4d-4e7a-9b1c-5d6e7f8a9b0c",
    "type": "user_feedback_attachment",
    "attributes": {
      "created_at": 1765443600000,
      "file_name": "invoice.pdf",
      "content_type": "application/pdf",
      "size": 183456
    }
  }
}
```

##### 400 Bad Request

* No file was uploaded under the key `file`
* The file is empty or larger than 10 MB
* The file is not a JPEG, PNG or PDF

```json
{
  "errors": [
    {
      "status": "400",
      "code": "BAD_REQUEST",
      "title": "Only JPEG, PNG and PDF files are allowed."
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
