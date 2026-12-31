---
description: Use Mechanic API tokens with the v1 API for trusted scripts, agents, CI, and the Mechanic CLI.
---

# API tokens and sync endpoints

The [Mechanic CLI](mechanic-cli.md) calls the same v1 HTTP API that you can use from your own client. The CLI also manages local files, signs you in through Shopify, checks previews and shows diffs.

**Already using a shop API token?** Your scripts and CI can keep using it. It does not grant event access. For a tool you use personally, sign in through Shopify alongside the existing token. Keep the credentials separate. Use the personal connection for event requests and never retry a denied event read with the shop token.

## Personal sign-in from a local client

On shops with connected access enabled, a trusted local application can request its own personal connection without installing the CLI. This grants **private event history and direct Task publishing** for up to 24 hours. Ask the person to approve only if they trust the client with both. For a single failure, prefer a [limited investigation](mechanic-cli.md#investigate-an-event).

Use HTTPS at `https://api.mechanic.dev`. Include `X-Mechanic-Shop-Domain: example.myshopify.com` on every request, replacing the example with the intended shop. Do not forward credentials on redirects.

1. Send `POST /v1/cli/start` with `Content-Type: application/json` and the body `{"operation":"connect","review_link":true}`. The first request needs no token. Keep the returned `ticket` private.
2. Show the person the returned `phrase` and a link to `https://admin.shopify.com/store/example/apps/mechanic/connect/<review_id>`. Use the shop handle and returned review ID. Ask them to verify the shop, account, request name and permissions in Shopify within five minutes. Opening the link grants nothing.
3. After approval, send `POST /v1/cli/collect` with the ticket as the bearer credential. If `pending` is true, wait for the decision. On success, store `result.token` securely and respect `result.expires_at`. The ticket can only collect the result once.
4. Use that personal credential as the bearer for `GET /v1/auth/verify` and event requests. The app’s Shopify session and credentials saved by the CLI stay private to those clients.
5. To renew, repeat the approval with the previous personal credential on the start request. Never substitute a shop token on denial. To disconnect, use `DELETE /v1/cli/device` with the personal credential.

### Read events

| Request | Result |
| --- | --- |
| `GET /v1/events/history` | Retained events for the past seven days by default. |
| `GET /v1/events/history?task_id=<id>` | The Task’s runs. Pass ISO timestamps with time zones in `since` and `until` to choose the range. |
| `GET /v1/events/trace?event_id=<id>` | Related events, runs and failures. |
| `GET /v1/events/<id>/logs` or `GET /v1/events/<id>/data` | Recorded logs or event input. |
| `GET /v1/events/results/<id>?kind=action` | A completed action result. Use `kind=task` for a Task run. |

History pages return `rows`. Keep the returned time range and Task ID fixed and pass `next_cursor` as `cursor` until it is empty. Only request private data needed to answer the question. Keep tickets, credentials, event data and results out of logs. Older connections may need a fresh approval for history.

Personal credentials work on selected endpoints. For unattended sync, globals, secrets and Function workflows, keep using the shop credentials described below.

## API tokens

For a failed run, use [an event investigation](mechanic-cli.md#investigate-an-event). A shop token can’t retrieve event history or grant access to live draft tests. Removing a staff account doesn’t revoke a shared token. Revoke any tokens that person could still use and update the affected integrations.

Create API tokens in the Mechanic app at **Settings > API tokens**.

Tokens are:

* shop-scoped
* shown once at creation
* revocable from Mechanic settings
* visible later only by name, creator, creation time, last-used time, and status
* accepted as `Authorization: Bearer <token>`
* usable as `MECHANIC_API_TOKEN` for the CLI and CI jobs

Treat tokens like passwords. A token can list incoming webhook topics, read task sync payloads, preview and publish tasks, read and write globals, and set, replace, or delete secrets for its shop until revoked. On a shop with Functions access, it can also read, check and save Function drafts. If the shop is separately enabled for API publication, every active token for that shop can submit saved revisions for live checkout. Shopify permissions are approved in Mechanic.

Use one token per device, repository, or automation. Each shop can have up to five active API tokens. If a token is leaked, revoke it and create a replacement.

{% hint style="warning" %}
API tokens are not granularly scoped in this version. Do not share a token with untrusted repositories, third-party scripts, or agents you would not trust with those shop permissions.
{% endhint %}

## Base URL and authentication

Production API base URL:

```text
https://api.mechanic.dev
```

Authenticate with a bearer token:

```bash
curl https://api.mechanic.dev/v1/auth/verify \
  -H "Authorization: Bearer $MECHANIC_API_TOKEN"
```

Without an expected shop, this only confirms that the token is valid. To verify that a token is valid for the shop your automation intends to use, include the shop domain:

```bash
curl https://api.mechanic.dev/v1/auth/verify \
  -H "Authorization: Bearer $MECHANIC_API_TOKEN" \
  -H "X-Mechanic-Shop-Domain: example.myshopify.com"
```

For a trusted automation project that needs a shop token, use the masked prompt in a local fish terminal.

```fish
mechanic auth login --shop-token
```

For CI jobs, store the token as a secret named `MECHANIC_API_TOKEN` and expose it to the job environment. Avoid typing raw tokens into shared shell commands, where history or process listings may expose them.

## Endpoints

The following endpoints are available to shop tokens, subject to shop features and permissions.

| Method | Path | Purpose |
| --- | --- | --- |
| `GET` | `/v1/auth/verify` | Verify the API token; include an expected shop so mismatched tokens are rejected without revealing another shop |
| `GET` | `/v1/shop/status` | Read current queue, backlog, and lag status |
| `GET` | `/v1/shop/deprecations` | Read unresolved Shopify API deprecations reported by the shop's tasks |
| `GET` | `/v1/webhooks` | List enabled incoming Mechanic webhooks for the authenticated shop |
| `GET` | `/v1/tasks` | List tasks available to sync |
| `GET` | `/v1/tasks/:id` | Read one task for sync |
| `POST` | `/v1/tasks/preview` | Preview local task content without saving |
| `POST` | `/v1/tasks/:id/preview` | Preview local draft content against an existing task, or preview the current saved task, without saving |
| `POST` | `/v1/tasks` | Create a task from sync payload |
| `PUT` | `/v1/tasks/:id` | Update a task from sync payload |
| `GET` | `/v1/functions` | List the shop’s current Function drafts |
| `GET` | `/v1/functions/:id` | Read one draft, including its saved definition and revision |
| `POST` | `/v1/functions/check` | Check a proposed definition with the shop’s publication compiler |
| `POST` | `/v1/functions` | Create a draft using a client-generated UUID |
| `PUT` | `/v1/functions/:id` | Save a draft using its last known `lock_version` |
| `POST` | `/v1/functions/:id/publish` | Submit a saved revision using its `lock_version` and a unique `request_id` |
| `GET` | `/v1/globals` | List shop globals, including values |
| `PUT` | `/v1/globals/:key` | Create or replace one shop global |
| `DELETE` | `/v1/globals/:key` | Delete one shop global |
| `GET` | `/v1/secrets` | List shop secret metadata only |
| `PUT` | `/v1/secrets/:key` | Create or replace one shop secret |
| `DELETE` | `/v1/secrets/:key` | Delete one shop secret |

{% hint style="info" %}
There is no `tasks new` API endpoint. `mechanic tasks new` is a local CLI command that creates a starter task file and helper folder in an initialized project. When that new local task is published, the CLI uses `POST /v1/tasks`, and Mechanic creates the remote task disabled.

`POST /v1/tasks` always creates a new task. It does not update an existing task by matching the task name or local slug. For direct HTTP creates, send an `Idempotency-Key` header with a UUID generated for the task you intend to create. Mechanic uses that UUID as the created task ID. Retrying with the same UUID returns the existing task instead of creating a duplicate, so use a different UUID for each intended task.
{% endhint %}

You can import portable Function JSON in the builder. The [Function draft commands in Mechanic CLI 0.2.0 and later](mechanic-cli.md#function-drafts) translate the portable file into the shop’s saved definition and carry forward matching Shopify selections and existing test expectations.

For most local task work, prefer the CLI commands that wrap these endpoints:

```bash
mechanic tasks preview order-tagger --json
mechanic tasks publish order-tagger --dry-run
mechanic tasks publish order-tagger
mechanic shop status
mechanic shop deprecations
```

Use `mechanic shop status --json`, or `GET /v1/shop/status` directly, when you
want an external monitor to alert on queue lag or waiting runs for the shop.

Use `mechanic shop deprecations --json` when a trusted script, agent, or
dashboard needs structured deprecation data. Use `GET /v1/shop/deprecations`
directly only when the automation needs to make HTTP requests itself. Add
`task_id` to focus on one task:

```bash
curl "https://api.mechanic.dev/v1/shop/deprecations?task_id=<task-id>" \
  -H "Authorization: Bearer $MECHANIC_API_TOKEN"
```

The response is capped and includes `total_count`, `limit`, and `truncated`.
Deprecation entries include task identity, task Shopify API version, request API
version, request method/path, occurrence count, and first/last occurrence times.
They do not include request bodies, request headers, response headers, tokens, or
other raw payload data.

`GET /v1/tasks` and `GET /v1/tasks/:id` also include `shopify_api_version` in
task sync envelopes, so scripts can see the configured API version without
fetching or parsing the task JSON separately.

## Incoming webhook topics

`GET /v1/webhooks` returns the configured source name and event topic for each enabled [Mechanic webhook](webhooks.md) in the token's shop. Send the bearer token and the expected shop domain as shown under [authentication](#base-url-and-authentication).

```json
{
  "webhooks": [
    { "event_source_name": "Warehouse", "event_topic": "user/stock/received" }
  ],
  "next_cursor": null
}
```

Each page contains up to 100 webhooks. Start with `GET /v1/webhooks`. When `next_cursor` is a string, pass the entire value as the URL-encoded `cursor` query parameter on the next GET to the same endpoint. Keep the same shop and authentication headers. Continue until `next_cursor` is `null`, including when the final page contains exactly 100 webhooks.

Cursors belong to one shop and expire after 24 hours. An invalid or expired cursor returns HTTP 400. Start again without a cursor to get a fresh list. Each page reflects the enabled webhooks at the time of the request, so changes made during listing can affect the results.

A shop with no enabled incoming webhooks receives `{"webhooks":[],"next_cursor":null}`. To copy a receiving URL or manage the webhook, open **Settings > Mechanic webhooks** in Mechanic.

## Globals and secrets

Globals and secrets are shop-level configuration values. See [Globals and secrets](globals-and-secrets.md) for task-author usage and safety details.

Globals store visible JSON values. `GET /v1/globals` returns those values:

```json
{
  "globals": [
    {
      "key": "warehouse_id",
      "value": "main",
      "created_at": "2026-06-10T12:00:00Z",
      "updated_at": "2026-06-10T12:00:00Z"
    }
  ]
}
```

Set or replace a global with:

```bash
curl https://api.mechanic.dev/v1/globals/warehouse_id \
  -X PUT \
  -H "Authorization: Bearer $MECHANIC_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"global":{"value":"main"}}'
```

Secrets store write-only string values. Secret responses never include the saved value. `GET /v1/secrets` returns metadata only:

```json
{
  "secrets": [
    {
      "key": "api_token",
      "value_present": true,
      "approximate_task_reference_count": 2,
      "created_at": "2026-06-10T12:00:00Z",
      "updated_at": "2026-06-10T12:00:00Z"
    }
  ]
}
```

Set or replace a secret by sending this JSON shape to `PUT /v1/secrets/:key`:

```json
{
  "secret": {
    "value": "<secret-value>"
  }
}
```

Avoid putting raw secret values in shell history. For most workflows, prefer the CLI's `mechanic secrets set --value-env` or `mechanic secrets set --from-stdin` commands.

## Preview and publish behavior

A preview evaluates the task without saving it, enabling it or performing any actions.

Use `POST /v1/tasks/preview` for local task content that is not linked to an existing Mechanic task. Use `POST /v1/tasks/:id/preview` when you want to preview draft local content in the context of an existing task. If no task body is sent to `/v1/tasks/:id/preview`, Mechanic previews the current saved task.

### Checking preview results

Send your task under the `task` key. Each entry in `task.preview_event_definitions` can include `expected_actions`. See the [complete example](../core/tasks/previews/events.md#check-what-your-task-would-do) for the input format. The public API uses your definitions or sample data for the topic. It doesn’t pull recent shop events to fill in missing examples.

Check the response’s top-level `status` even on HTTP 200. It is `passed` only when all runs and requested checks succeed. It is `failed` if a task or action fails, a checked event doesn’t run, or any expectation differs. A mismatch can fail a preview with zero failed runs. Invalid expectations return HTTP 400 with `status` set to `invalid` and details in `errors.preview_event_definitions`.

When you supply checks, `expectations` contains one result per checked definition, in definition order. Use the zero-based `definition_index` to match a result to its input and `event_index` to find the event in `events` when present. The two indexes can differ. The array is omitted for a preview without checks.

| Result `status` | Meaning |
| --- | --- |
| `passed` | Counts and all requested email fields matched. |
| `mismatch` | Compare `expected` with `actual` and inspect `mismatched_fields` for names like `email.to`. |
| `not_run` | No task ran for this definition. Check the subscriptions. |
| `runtime_error` | A task or action failed. Inspect the corresponding run error. |

The last two results omit `actual`. Before accepting a preview in an integration, verify that every requested check has a corresponding passing result.

### Publishing a task

Publishing writes task content to Mechanic. It does not enable or disable an existing task. New tasks created through task sync are created disabled. Review and enable them in the app when they are ready.

Updates require remote-change protection. Send `previous_content_hash` with `PUT /v1/tasks/:id` so Mechanic can reject stale updates instead of overwriting newer changes. This must be the `content_hash` from the task version your client last read from Mechanic, not a hash of the outgoing local payload. Use `force` only as an intentional bypass when your local payload should replace the current Mechanic task.

## Rate limits and errors

The task sync API has its own rate limits, separate from Shopify Admin API rate limits. If Mechanic returns `429 Too Many Requests`, respect the `Retry-After` response and retry later.

Current task sync limits:

* public API requests: 120/min per IP, checked before token authentication
* authenticated API token requests: 300/min per token
* task writes: 120/min per token
* shop status requests: 60/min per token
* task previews allow 30 requests per minute per token, within a shop limit of 120 per minute shared by editor sessions and API tokens
* at most two previews per token and four per shop can run at once. The shop limit includes the editor

A request with multiple preview events counts once, even if the task fails validation. Capacity refills continuously. Function checks also use the token’s preview allowance and the shared concurrency slots.

If a preview returns HTTP 429, there is no result for that draft. Wait at least as long as `Retry-After` specifies, then retry the latest draft only. Keep saves and publishes out of this retry loop. The [task editor](../core/tasks/previews/#when-a-preview-is-unavailable) retries rate-limited previews automatically.

Common responses:

| Status | Meaning |
| --- | --- |
| `401` | Missing, invalid, or revoked API token |
| `403` | Token is not allowed to access this shop or API surface |
| `400` | Invalid request, validation error, or missing update guard such as `previous_content_hash` or `force` |
| `404` | Task not found for this shop |
| `409` | Remote task changed since the last known content hash |
| `429` | Rate limit reached; retry after the indicated delay |

## GitHub Actions

If you use generated GitHub Actions, store the token as a repository or organization secret named `MECHANIC_API_TOKEN`.

Pull request validation does not need a Mechanic token. Deploy and sync workflows do.

{% hint style="warning" %}
Use deploy and sync workflows only in trusted repositories. Consider GitHub environment protection, branch restrictions, and reviewer approval before workflows can publish to Mechanic.
{% endhint %}

## What is not included yet

This is not a general-purpose Mechanic API reference. This version does not document SDKs, token scopes, task deletion, task enabling/disabling, event APIs, run APIs, webhook creation, editing or deletion, fleet management, or formal public API versioning beyond the documented v1 surface.

Start with [Local task development with the Mechanic CLI](mechanic-cli.md) unless you specifically need direct HTTP automation.
