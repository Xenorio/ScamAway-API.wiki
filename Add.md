# POST /api/add

Add a domain to the blocklist. This endpoint requires authorization.

### Headers:
|Name|Value|
|---|---|
|Authorization|Your API Key|
|Content-Type|"application/json"|

### Body:
|Field|Value|Optional|
|---|---|---|
|domain|The domain that should be added|❌|
|reason|Reason for adding the domain|✔️|

### Response:
```
Success
```

### Errors:
- No domain provided
- Domain is already being blocked