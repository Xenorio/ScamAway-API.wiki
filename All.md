# GET /api/all

Get a list of all blocked domains, excluding externally checked ones (for those, use https://phish.sinking.yachts/v2/all)

### Response:
```json
[
    {
        "domain": string,
        "reason": string
    },

    ...

]
```