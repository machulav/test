# Make.com Custom Apps — Detailed Reference

Deeper detail for directives, connection flows, and IML. Read alongside
`SKILL.md`. Source: https://developers.make.com/custom-apps-documentation

## Connection types in detail

### API Key (`apikey`)
Parameters collect the secret; communication optionally validates it.

```json
{
  "type": "apikey",
  "parameters": [
    { "name": "apiKey", "type": "text", "label": "API Key", "required": true }
  ],
  "communication": {
    "url": "https://api.example.com/me",
    "method": "GET",
    "headers": { "Authorization": "Bearer {{parameters.apiKey}}" },
    "response": {
      "metadata": { "type": "text", "value": "{{body.email}}" },
      "error": { "message": "Invalid API key" }
    }
  }
}
```

`response.metadata` sets the label shown for the saved connection.

### Basic (`basic`)
Same shape with `username` / `password` text+password parameters; usually sent
via a Basic auth header.

### OAuth 2.0 (`oauth2`)
Communication is a **collection keyed by flow step**:

```json
{
  "type": "oauth2",
  "communication": {
    "authorize": {
      "qs": {
        "client_id": "{{ifempty(parameters.clientId, common.clientId)}}",
        "redirect_uri": "{{oauth.redirectUri}}",
        "response_type": "code",
        "scope": "{{join(oauth.scope, ' ')}}"
      },
      "url": "https://example.com/oauth/authorize",
      "response": { "temp": { "code": "{{query.code}}" } }
    },
    "token": {
      "url": "https://example.com/oauth/token",
      "method": "POST",
      "body": {
        "code": "{{temp.code}}",
        "grant_type": "authorization_code",
        "client_id": "{{ifempty(parameters.clientId, common.clientId)}}",
        "client_secret": "{{ifempty(parameters.clientSecret, common.clientSecret)}}",
        "redirect_uri": "{{oauth.redirectUri}}"
      },
      "response": {
        "data": {
          "accessToken": "{{body.access_token}}",
          "refreshToken": "{{body.refresh_token}}"
        },
        "expires": "{{addSeconds(now, body.expires_in)}}"
      }
    },
    "refresh": {
      "condition": "{{data.expires < addMinutes(now, 15)}}",
      "url": "https://example.com/oauth/token",
      "method": "POST",
      "body": { "grant_type": "refresh_token", "refresh_token": "{{data.refreshToken}}" },
      "response": { "data": { "accessToken": "{{body.access_token}}" } }
    },
    "info": {
      "url": "https://example.com/me",
      "headers": { "Authorization": "Bearer {{connection.accessToken}}" }
    }
  }
}
```

Steps: `authorize` → user consents; `token` → exchange code; `refresh` →
refresh when near expiry (gated by `condition`); `info` → validate / label.
Store `client_id`/`client_secret` in the app's **common data** (`{{common.*}}`)
so end users don't need them.

## Response directives (inside `response`)

| Directive    | Purpose |
|--------------|---------|
| `output`     | The bundle(s) returned. IML expression or object. |
| `iterate`    | IML to an array; runs `output` per element; exposes `item` (+ `item.index`). |
| `limit`      | Caps number of returned bundles (wire to a `limit` parameter). |
| `wrapper`    | Post-processes final output; `output` context var holds the processed result. |
| `temp`       | Sets `{{temp.*}}` for subsequent requests / pagination. |
| `pagination` | Defines the follow-up request to get the next page. |
| `error`      | Custom error message; can branch per status code. |
| `type`       | Declares output types for downstream mapping. |
| `valid`      | IML boolean — treat as error when false even on 2xx. |

### Iterate + output

```json
"response": {
  "iterate": "{{body.results}}",
  "output": {
    "id": "{{item.id}}",
    "name": "{{item.name}}",
    "createdAt": "{{item.created_at}}"
  },
  "limit": "{{parameters.limit}}"
}
```

### Pagination patterns

Offset/limit:
```json
"pagination": {
  "qs": { "offset": "{{body.pagination.offset + 100}}" },
  "condition": "{{body.pagination.has_more}}"
}
```

Cursor (using `temp`):
```json
"response": { "temp": { "cursor": "{{body.next_cursor}}" } },
"pagination": {
  "qs": { "cursor": "{{temp.cursor}}" },
  "condition": "{{if(temp.cursor, true, false)}}"
}
```

`condition` decides whether to fetch another page. Context (`body`, `headers`,
`temp`) is available just like in `response`.

### Error handling

```json
"response": {
  "error": {
    "400": { "message": "Bad request: {{body.message}}" },
    "401": { "type": "ConnectionError", "message": "Re-authenticate." },
    "message": "[{{statusCode}}] {{body.error.message}}"
  }
}
```
4xx/5xx fail automatically. Define `error` in **base** for app-wide behavior and
override per module as needed. Error `type` can map to Make error categories
(e.g. `ConnectionError`, `DataError`, `RateLimitError`).

## Parameter field types

Common `type` values for parameters / interface fields:

`text`, `number`, `boolean`, `select`, `array`, `collection`, `date`,
`email`, `url`, `password`, `filename`, `file` (buffer), `pattern`, `time`,
`timezone`, `color`, `hidden`, `uinteger`.

Useful field keys: `name`, `label`, `type`, `required`, `default`, `help`,
`options` (for `select`), `spec` (sub-fields of `array`/`collection`), `multiple`,
`mappable` (set `false` to force static), `nested`.

Dynamic options come from an **RPC**:
```json
{ "name": "projectId", "type": "select", "label": "Project",
  "options": "rpc://listProjects" }
```

## RPCs (Remote Procedure Calls)

Server-side helpers that return data to the editor — typically to populate a
`select` dropdown or generate dynamic fields. An RPC has its own communication
block and returns `{ label, value }` items via `output`/`iterate`.

```json
{
  "url": "/projects",
  "method": "GET",
  "response": {
    "iterate": "{{body.projects}}",
    "output": { "label": "{{item.name}}", "value": "{{item.id}}" }
  }
}
```

## Webhooks (for instant triggers)

A `webhooks/` entry defines how to verify and parse incoming requests; the
instant-trigger module references it. For managed webhooks, you also define
`attach`/`detach` communication to register/unregister the webhook URL with the
remote API automatically when the user adds/removes the trigger.

```json
{
  "type": "web",
  "communication": {
    "verification": { /* echo challenge if the API requires it */ },
    "respond": { "status": 200 }
  },
  "output": "{{body}}"
}
```

## IML built-in functions (selected)

- **String**: `length`, `upper`, `lower`/`toLower`, `capitalize`, `trim`,
  `substring`, `replace`, `split`, `join`, `contains`, `startcase`, `ascii`,
  `encodeURL`, `decodeURL`, `escapeHTML`, `stripHTML`, `toBinary`, `toString`.
- **Math/number**: `parseNumber`, `round`, `ceil`, `floor`, `min`, `max`, `sum`,
  `average`, `formatNumber`.
- **Date**: `now`, `formatDate`, `parseDate`, `addSeconds`, `addMinutes`,
  `addHours`, `addDays`, `addMonths`, `addYears`, `setHour`, `dateDifference`.
- **Logic**: `if`, `ifempty`, `switch`, `get`, `omit`, `pick`, `keys`, `values`,
  `merge`, `map`, `first`, `last`, `distinct`, `sort`, `flatten`, `length`.
- **Type/encode**: `base64`, `sha`, `md5`, `hmac`, `uuid`, `toCollection`,
  `fromEntries`, `parseJSON`, `toJSON`.

### Custom IML functions

Plain JS, callable from any IML expression. Use for logic built-ins can't cover.

```javascript
function fullName(first, last) {
  return `${first} ${last}`.trim();
}
```
Call: `{{fullName(parameters.first, parameters.last)}}`. Functions can call other
custom functions and a subset of standard JS; they run sandboxed on Make's side.

## Context variables by block

| Variable        | Available in                                  |
|-----------------|-----------------------------------------------|
| `parameters`    | module communication, parameters              |
| `connection`    | anywhere after a connection is established     |
| `common`        | app-wide secrets (e.g. OAuth client id/secret)|
| `data`          | connection-stored data (tokens)               |
| `body`,`headers`| inside `response` of the current request       |
| `item`          | inside an `iterate`                            |
| `temp`          | after being set, in later requests/pagination |
| `oauth`         | OAuth flow steps (`redirectUri`, `scope`)      |
| `query`         | OAuth `authorize` callback query params        |
| `output`        | inside `wrapper`                               |

## VS Code / Apps SDK workflow

1. Install the **`Integromat.apps-sdk`** extension.
2. Add your Make API token / connect to your zone (e.g. `eu1`, `us1`).
3. Pull the app into a local folder; each block (base, connections, modules,
   rpcs, webhooks) is an editable file. Changes sync to Make on save.
4. Commit the folder to git for version control and review.

Editor tip: every test run shows the raw request/response log — the primary tool
for debugging communication, IML evaluation, and pagination.
