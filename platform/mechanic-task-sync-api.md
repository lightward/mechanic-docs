---
description: Use Mechanic API tokens with the v1 API for trusted scripts, agents, CI, and the Mechanic CLI.
---

# API tokens and sync endpoints

Mechanic API tokens authenticate v1 API workflows for one shop. They are used by the [Mechanic CLI](mechanic-cli.md), and may also be used by trusted scripts, agents, and CI jobs that need direct HTTP access to tasks, Function drafts, shop status, incoming webhook topics, Shopify API deprecation visibility, and [globals and secrets](globals-and-secrets.md).

{% hint style="info" %}
The CLI is the recommended client. It wraps this API with local task validation, content hashes, idempotency keys, preview commands, diff output, and safer publish flows. Direct HTTP use is for CLI-compatible automation, not a broad public API platform.
{% endhint %}

## API tokens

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

For local CLI use, store the token outside the project with:

```bash
mechanic auth login
```

For CI jobs, store the token as a secret named `MECHANIC_API_TOKEN` and expose it to the job environment. Avoid typing raw tokens into shared shell commands, where history or process listings may expose them.

## Endpoints

This API is intentionally narrow. It covers task sync, task preview, Function drafts and publication, shop queue
status, incoming webhook topics, Shopify API deprecation visibility, and shop globals and secrets for the authenticated shop. Use
direct HTTP only for trusted automation that can safely store a shop API token.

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

### Staging pilot for reviewed saves

Only approved staging shops can use this workflow. The [CLI review commands](mechanic-cli.md#review-a-task-on-staging), Ask Mechanic and MCP use the same checks. No shared task draft is created.

On `https://api-staging.mechanic.dev`, verify the token with `GET /v1/auth/verify` and match `shop.shopify_domain` to the intended shop. Include the bearer token and `X-Mechanic-Shop-Domain` on every request. Keep review tokens private.

1. Send the complete `task` to `POST /v1/task_authoring/preview`. Include `task_id` only when replacing a disabled task. Use up to 20 synthetic events and 96 KiB of task JSON. Include [expected actions](../core/tasks/previews/events.md#check-what-your-task-would-do) on each event and cover every subscription.
2. Read `preview.status` even on HTTP 200. Review the normalized `task` against `before`, along with `shop`, `task_id`, checks, diagnostics and `preview.permissions.required_by_preview`. Only a passing preview returns a usable `review_token`.
3. After the person confirms, send the returned `task`, `task_id` and `review_token` to `POST /v1/task_authoring/save` with the same credentials within 15 minutes. Mechanic repeats the checks. Verify `status` is `saved`, `enabled_at_save` is false and the shop and task ID match. Review permissions in Mechanic before enabling.

Across clients, each staging shop can request 30 authoring previews and 6 reviewed saves per minute. Saves also consume preview capacity. Each staging shop can make 10 Task creation requests per minute across the editor, ordinary API and reviewed saves. Up to 100 saved tasks per shop are allowed by default, including disabled tasks. At the limit, editing, previewing and deleting existing tasks still work. Email [team@usemechanic.com](mailto:team@usemechanic.com) to request an increase.

On HTTP 409, check the current task and repeat the review. HTTP 422 indicates the shop reached its saved task limit. On HTTP 429, wait for `Retry-After`. Never retry a save automatically.

### New Form and Function drafts on staging

Use the same staging authentication, shop verification and [client review process](mechanic-cli.md#review-forms-and-functions-on-staging). These routes share the 30 reviews and 6 saves per minute across all three resource types. The shop also needs access to the relevant builder and Form surface.

| Resource | Review a new definition | Save the reviewed version |
| --- | --- | --- |
| Form | `POST /v1/form_authoring/preview` | `POST /v1/form_authoring/save` |
| Function | `POST /v1/function_authoring/preview` | `POST /v1/function_authoring/save` |

Run the shared builder checks locally. Send the normalized builder object under `definition` without an ID. Forms need no linked webhook. Keep Form cases local and include Function test carts in the definition. The server validates the document and returns `shop`, `definition` and a private `review_token`. A Form receives its ID at this step. No draft is saved until confirmation.

Show the exact returned definition to the person reviewing the change. After confirmation send that definition and token to the matching save route within 15 minutes with the same credentials. Verify the shop, returned UUID, `status: "saved"` and `active: false`. These routes create new drafts only. Each shop can save up to 100 Forms and 100 unarchived Function drafts. A replay conflicts. Check the builder after any ambiguous response.

### Live changes on staging

Live changes require separate shop access. **Every active API token for an eligible shop** can request reviews and submit confirmations. Only grant tokens to clients you trust to show the exact change and require a human decision. A receipt binds the two requests. The server cannot verify who pressed the button.

1. Verify the shop as above. Send `POST /v1/activation/review` with only the saved item's `kind`, UUID `id` and `action`. For `task` use `enable` or `disable`. For `form` use `publish` or `unpublish`. For `function` use `activate` or `deactivate`. Function activation also requires access to API publishing.
2. Verify the returned `shop`, `kind`, `id` and `action`. Show the name, version, exact definition and all warnings to the reviewer. Keep the response private. Reversals use the live version. Do not send the definition or receipt to a model.
3. Only after explicit confirmation, verify the same shop again. Within five minutes send `POST /v1/activation/confirm` with the same three fields plus the private `review_token`, using the same credential. A save receipt cannot authorize this step.
4. Check the returned target and action. For `confirmed`, verify that `active` matches the requested state. For `pending`, `active` is null. Check Shopify publication history in Mechanic. Never retry a confirmation automatically.

The shop shares 30 live reviews and 6 confirmations per minute across clients and resource types. Preview limits still apply. On HTTP 403 check permissions, tests and builder prerequisites. On 409 or an uncertain outcome check the saved and live versions before starting again. Respect `Retry-After` on 429.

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
