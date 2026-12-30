# List findings

Returns the findings from your latest scan. Use this endpoint to send findings to a ticketing system, a dashboard, or an AI agent.

```http
GET https://api.quillgate.example/v1/findings
```

## Authentication

Send your API key in the `Authorization` header. To create a key, go to **Settings > API keys**.

> **Important:** Treat the key like a password. Do not save it in your code or in a Git repository.

## Query parameters

All parameters are optional.

| Parameter | Type | Description |
| --- | --- | --- |
| `status` | string | `open`, `waiting_for_owner`, or `reviewed`. Default: `open`. |
| `confidence` | string | `high`, `medium`, or `low`. If omitted, returns all levels. |
| `limit` | integer | Number of findings to return, from 1 to 100. Default: 20. |
| `cursor` | string | [Where does the value come from? What if it's omitted?] |

## Example request

```bash
curl "https://api.quillgate.example/v1/findings?confidence=medium&limit=1" \
  -H "Authorization: Bearer $QUILLGATE_API_KEY"
```

## Example response

```json
{
  "findings": [
    {
      "id": "fnd_1042",
      "type": "inactive_admin",
      "account": "backup-admin@company.example",
      "status": "open",
      "confidence": "medium",
      "evidence": {
        "last_sign_in": "2026-08-14",
        "days_inactive": 128,
        "admin_roles": ["Global administrator"]
      },
      "not_checked": ["API token activity"],
      "detected_on": "2026-12-20"
    }
  ],"next_cursor": "eyJpZCI6...",
"has_more": true
}
```

## Response fields

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique ID of the finding. |
| `type` | string | Type of finding, such as `inactive_admin`. |
| `account` | string | Account to review. |
| `status` | string | Review status of the finding. |
| `confidence` | string | How complete the evidence is. |
| `evidence` | object | Facts that led to the finding. |
| `not_checked` | array | Data that Quillgate could not see. Empty if nothing was missing. |
| `detected_on` | string | Date of the scan, in `YYYY-MM-DD` format. |
| `next_cursor` | string or null | Cursor for the next page. `null` on the last page. |
| `has_more` | boolean | `true` if there are more findings to return. `false` on the last page. |

> **Using the response in an AI agent?** Always pass `confidence` and `not_checked` along with the finding. Without them, the agent can present an incomplete result as certain.

## Get all findings

Each response returns up to 100 findings. If there are more, use the cursor to get them one page at a time.

1. Send a request without the `cursor` parameter. To get the most findings per page, set `limit` to `100`.

   ```bash
   curl "https://api.quillgate.example/v1/findings?status=open&limit=100" \
     -H "Authorization: Bearer $QUILLGATE_API_KEY"
   ```

2. In the response, check `has_more`. If it is `false`, you have all the findings.
3. If `has_more` is `true`, copy the value of `next_cursor` exactly as it appears.
4. Send the request again with the same filters, and add the value as `cursor`.

   ```bash
   curl "https://api.quillgate.example/v1/findings?status=open&limit=100&cursor=NEXT_CURSOR" \
     -H "Authorization: Bearer $QUILLGATE_API_KEY"
   ```

5. Repeat steps 2 to 4 until `has_more` is `false`.

> **Important:** Keep `status` and `confidence` the same for every page. If you change them, the API returns a `400` error.

Each cursor expires after 1 hour. If yours expires, start again from the first page.

All pages come from the same scan, even if a new scan finishes in the meantime. To get findings from the new scan, start again without a cursor.

## Errors

| Code | Meaning | What to do |
| --- | --- | --- |
| `400` | A parameter is not valid. | Check the parameter values in the table above. |
| `400` `invalid_cursor` | The cursor has expired, or it was changed or cut off. | Check that you copied the full `next_cursor` value. If you did, start again from the first page. |
| `400` `filter_mismatch` | `status` or `confidence` changed between pages. | Use the same filters as in your first request, or start again without a cursor. |
| `401` | The API key is missing or not valid. | See [The API returns a 401 error](troubleshooting.md#the-api-returns-a-401-error). |
| `429` | Too many requests. | See [The API returns a 429 error](troubleshooting.md#the-api-returns-a-429-error). |
