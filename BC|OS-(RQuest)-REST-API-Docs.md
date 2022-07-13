# Open API (Swagger)

The primary source of documentation for BC|OS API v2 should be the service's OpenAPI (Swagger) spec.

The best way to access this is on an instance of RQuest: `http(s)://<rquest-domain(:port)>/bcos-rest/swagger-ui.html#/`

> ℹ️ API Credentials may be required.

[This page](bcos-api-swagger) provides a snapshot of the OpenAPI spec in JSON for where that may be useful.

# Supporting Documentation

Provided here is some supporting documentation, particularly around expected payload schema, not currently provided in the OpenAPI spec.

> ℹ️
> Note that Hutch 1.x uses the new "tasks" API, not the deprecated "connector" API (which was used by the original proof-of-concept).

## Example usage relevant to Hutch

### Getting the next query job

- Make a GET Request to `http(s)://<rquest-domain(:port)>/bcos-rest/api/task/nextjob/<rquest-collection-id>.a`
  - note the `.a` after the collection id, which indicates the type of job (query).
- Authenticate the request with a "Basic Auth" header.

### Posting results

- Make a POST Request to `http(s)://<rquest-domain(:port)>/bcos-rest/api/task/result/<uuid>/<rquest-collection-id>}`
- Authenticate the request with a "Basic Auth" header.

  **Request Body**
  
  ```
  {
    "collection_id": "RQ-CC-3278e0f7-b22d-4806-a654-700de32e11cc",
    "status": "OK"
    "protocolVersion": "2",
    "queryResult": {
    "count": 765,
    "files": []
    }
  }
  ```
  
  **Response Codes**:
   Success Code|Content
    ---|---
    200|Job Saved|
    404|UUID not found; Collection ID not found
    500|Job submitting failed null


## Supporting documents

These documents contain request and response payload schema.

- PDF: [BC|RQUEST Client API - protocol v2 (April 2022)](https://github.com/link-lite/hutch/files/8940074/PD-1129021445-010422-1458.pdf)
- PDF: [BC|RQUEST API Summary (Sep 2021)](https://github.com/link-lite/hutch/files/8940071/BC_RQUEST.API.Summary.-.Sep.2021.pdf)

## Internal development notes

The development team has a test Rquest instance. Developers can get suitable details for `rquest-domain`, `rquest-collection-id`, and Basic Auth credentials via Teams.
