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
  ]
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

> **Using the response in an AI agent?** Always pass `confidence` and `not_checked` along with the finding. Without them, the agent can present an incomplete result as certain.

## Errors

| Code | Meaning | What to do |
| --- | --- | --- |
| `400` | A parameter is not valid. | Check the parameter values in the table above. |
| `401` | The API key is missing or not valid. | See [The API returns a 401 error](troubleshooting.md#the-api-returns-a-401-error). |
| `429` | Too many requests. | See [The API returns a 429 error](troubleshooting.md#the-api-returns-a-429-error). |
