# GET /api/check

Check if a domain is in the blocklist

### Parameters:
|Field|Value|Optional|
|---|---|---|
|domain|The domain to be checked|❌|

### Response:
```json
{
    "blocked": boolean,
    "reason": string
}
```

### Errors:
- No domain provided