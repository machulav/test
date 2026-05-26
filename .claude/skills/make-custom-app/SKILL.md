---
name: make-custom-app
description: >-
  Build, edit, and debug custom apps (integrations) for the Make.com automation
  platform. Use when working with a Make app's JSON config — the base,
  connections (API key / OAuth 2.0 / Basic), modules (action, search, polling
  trigger, instant/webhook trigger, universal), RPCs, webhooks, IML
  (Integromat Markup Language) expressions, communication/response directives
  (pagination, iterate, wrapper, temp, error handling), or the Make Apps SDK /
  VS Code extension. Triggers on mentions of Make.com / Integromat custom apps,
  IML, app blocks, or files like base.imljson, connections, and modules.
---

# Make.com Custom Apps

Build integrations ("custom apps") for the Make.com automation platform. Apps
are defined declaratively as JSON/IML blocks — no server to host. Make runs the
HTTP requests you describe and pipes data between modules in a user's scenario.

Official docs: https://developers.make.com/custom-apps-documentation

## When to use this skill

- Creating a new Make custom app or adding modules/connections to one
- Writing or debugging IML expressions (`{{...}}`)
- Configuring the communication object, pagination, iterate, error handling
- Setting up API key / OAuth 2.0 / Basic connections
- Working with the Make Apps SDK (VS Code extension `Integromat.apps-sdk`)

For exhaustive directive/IML detail, read `reference.md` in this skill folder.

## App anatomy

Every app is the same five building blocks:

```
my-app/
├── base            # Shared HTTP settings inherited by every module
├── connections/    # Auth definitions (API key, OAuth 2.0, Basic)
├── modules/        # The actions exposed in the scenario builder
├── rpcs/           # Remote Procedure Calls — dynamic dropdowns / fields
└── webhooks/       # Endpoints that power instant (webhook) triggers
```

### Base

Common settings every module inherits. Put anything shared here: `baseUrl`,
`authorization` headers, default error handling, sanitization.

```json
{
  "baseUrl": "https://api.example.com/v1",
  "headers": {
    "Authorization": "Bearer {{connection.apiKey}}"
  },
  "response": {
    "error": {
      "message": "[{{statusCode}}] {{body.error.message}}"
    }
  }
}
```

### Connections

Let the user supply their own credentials. Three types:

| Type        | Use for                                                        |
|-------------|----------------------------------------------------------------|
| API Key     | A single secret/token. Most common, simplest.                  |
| Basic       | username + password.                                           |
| OAuth 2.0   | Services needing authorize/token/refresh flows + scopes.       |

A connection has **parameters** (what the user fills in) and **communication**
(an optional request that validates the credentials, e.g. call `/me`).

```json
{
  "type": "apikey",
  "parameters": [
    { "name": "apiKey", "type": "text", "label": "API Key", "required": true }
  ],
  "communication": {
    "url": "https://api.example.com/v1/me",
    "headers": { "Authorization": "Bearer {{parameters.apiKey}}" },
    "response": { "error": { "message": "Invalid credentials" } }
  }
}
```

Inside a module/base, reference saved values with `{{connection.<name>}}`.

### Modules

Module types — pick by what the endpoint does:

| Type                  | When to use                                                       | HTTP    |
|-----------------------|-------------------------------------------------------------------|---------|
| **Action**            | Create / read / update / delete a *single* record.                | POST/PATCH/PUT/GET/DELETE |
| **Search**            | Return *multiple* records (array). Supports `pagination`.         | GET     |
| **Trigger (polling)** | Periodically check for new items. Static params only.             | GET     |
| **Instant Trigger**   | Fire immediately via a webhook (paired with a `webhooks/` entry). | —       |
| **Universal**         | "Make an API call" catch-all — user supplies path/method/body.    | any     |

Rules of thumb:
- An **action** must never paginate or `iterate`. Need many results → make it a **search**.
- A **search** / polling **trigger** should return everything via pagination,
  but expose a `limit` parameter so users can cap output.
- A trigger is always first in a scenario, so its parameters are static (not mappable).

A module has three concerns: **Parameters** (user inputs), **Communication**
(the HTTP request), and **Output / Interface** (the bundle shape returned).

## Communication object

Defines the request and how to process the response. Key fields:

```json
{
  "url": "/users/{{parameters.id}}",
  "method": "GET",
  "qs":      { "limit": "{{parameters.limit}}" },
  "headers": { "X-Custom": "value" },
  "body":    { "name": "{{parameters.name}}" },
  "response": {
    "output": "{{body.data}}",
    "iterate": "{{body.items}}",
    "limit": "{{parameters.limit}}",
    "error": { "message": "{{body.error}}" }
  }
}
```

Response-handling directives (inside `response`):

- **`output`** — shape of the bundle(s) returned to the user.
- **`iterate`** — IML pointing to an array; runs `output` per item, exposing `item`.
- **`wrapper`** — post-process the whole output (`output` context var available).
- **`temp`** — stash values (`{{temp.x}}`) for use in later requests / pagination.
- **`pagination`** — how to fetch the next page (search/trigger only).
- **`error`** — 4xx/5xx auto-fails; customize the message, optionally per status code.

`communication` may be a single object (one request) or an **array** of objects
to chain multiple requests.

## IML (Integromat Markup Language)

`{{ }}` expressions inside the JSON config. Reference inputs and transform data:

```
{{parameters.name}}          # user input
{{connection.apiKey}}        # saved credential
{{body.data.id}}             # response body
{{item.id}}                  # current item inside an iterate
{{temp.cursor}}              # temp variable
{{toLower(body.title)}}      # built-in string fn
{{formatDate(now, 'YYYY-MM-DD')}}
{{if(parameters.x, 'a', 'b')}}
```

You can also define **custom IML functions** (plain JavaScript) for logic the
built-ins don't cover, and call them from any block.

## Build workflow

1. Log in to Make → **Custom apps** in the left sidebar → **+ Create app**
   (set name, description, theme color, language, audience).
2. Choose an editor: the in-browser JSON editor, or the **VS Code extension**
   (`Integromat.apps-sdk`) which syncs local files to Make via API — better for
   version control and a real editor.
3. Define the **base** (baseUrl + shared auth/error handling).
4. Add a **connection** and test that validation succeeds.
5. Add **modules** one at a time; test each with real credentials in a scenario.
6. Add **RPCs** for dynamic dropdowns and **webhooks** for instant triggers.
7. Iterate using the editor's request/response logs to debug communication.

## Common pitfalls

- Putting pagination/iterate in an **action** module — use a **search** instead.
- Forgetting a `limit` param on search/trigger modules → unbounded output.
- Hardcoding secrets instead of referencing `{{connection.*}}`.
- Mappable parameters on a trigger (must be static — it runs first).
- Not customizing `response.error` → users see opaque platform errors.

## Key reference links

- Overview: https://developers.make.com/custom-apps-documentation
- Base: https://developers.make.com/custom-apps-documentation/app-components/base/error-handling
- Connections (OAuth2): https://developers.make.com/custom-apps-documentation/app-components/connections/oauth2
- Modules: https://developers.make.com/custom-apps-documentation/app-components/modules
- Communication / responses: https://developers.make.com/custom-apps-documentation/component-blocks/api
- Pagination: https://developers.make.com/custom-apps-documentation/app-blocks/api/pagination
- Iterate: https://developers.make.com/custom-apps-documentation/component-blocks/api/handling-responses/iterate
- Custom IML functions: https://developers.make.com/custom-apps-documentation/app-structure/iml-functions
- Build tutorial: https://www.make.com/en/how-to-guides/build-custom-app-in-make
