# POST /api/remove

Remove a domain from the blocklist. This endpoint requires authorization.

### Headers:
|Name|Value|
|---|---|
|Authorization|Your API Key|
|Content-Type|"application/json"|

### Body:
|Field|Value|Optional|
|---|---|---|
|domain|The domain that should be added|❌|

### Response:
```
Success
```

### Errors:
- No domain provided
- Domain is not being blocked