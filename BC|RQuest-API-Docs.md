The primary source of documentation for BC|RQuest API v2 should be the service's OpenAPI (Swagger) spec.

However, provided here is some supporting documentation, particularly around expected payload schema, not currently provided in the OpenAPI spec.

> ℹ️
> Note that HUTCH 1.x uses the new "tasks" API, not the deprecated "connector" API (which was used by the original proof-of-concept).

## Example usage relevant to HUTCH

### Getting the next query job

- Make a GET Request to `http(s)://<rquest-domain(:port)>/bcos-rest/api/task/nextjob/<rquest-collection-id>.a`
  - note the `.a` after the collection id, which indicates the type of job (query).
- Authenticate the request with a "Basic Auth" header.

## Supporting documents



## Internal development notes

