---
description: Edit Mechanic tasks locally, preview changes, and sync them with your shop.
---

# Local development with the Mechanic CLI

Use the Mechanic CLI to keep tasks in local files. Edit them in your own tools, preview changes, and sync your work with the shop.

This is the recommended path for task work that belongs in Git, needs review, or benefits from an editor, an AI coding tool, or a repeatable deployment process.

{% hint style="info" %}
The CLI uses a shop API token for connected commands. If you are building custom scripts, see [API tokens and sync endpoints](mechanic-task-sync-api.md). For most users, start with the CLI.
{% endhint %}

## How it fits together

Each CLI project is connected to one Mechanic shop. The project contains:

* `mechanic.json`, which identifies the shop and API host
* `.mechanic/links.json`, which remembers which local files match which tasks in Mechanic
* `tasks/*.json`, which are the canonical task files

Mechanic task JSON is the portable format. It is the same general shape used by [Import and export](../core/tasks/import-and-export.md). Because editing long Liquid and Markdown strings inside JSON is awkward, the CLI can also split one task into a helper folder with separate files for Liquid, docs, subscriptions, and JavaScript.

In short:

* JSON files are the source of truth for syncing.
* Helper folders are the comfortable editing format.
* Bundle helper folders back into JSON before publishing.

## Set up a local task project

{% stepper %}
{% step %}

### Install the CLI

The Mechanic CLI requires Node.js 22 or higher.

```bash
npm install -g @lightward/mechanic-cli
```

To check your installed CLI version against the latest published version:

```bash
mechanic version
```

{% endstep %}
{% step %}

### Create an API token

In the Mechanic app, open **Settings > API tokens** and create a token for this device, repository, or automation.

Copy the token immediately. Mechanic only shows it once.

{% endstep %}
{% step %}

### Initialize the project

Create a folder for the shop's task files, then initialize it:

```bash
mkdir example-mechanic-tasks
cd example-mechanic-tasks
mechanic init --shop example.myshopify.com
```

When prompted, paste the API token from Mechanic. The CLI stores it outside the project folder.

{% endstep %}
{% step %}

### Choose how to start

After initializing the project, choose one path.

**Bring one existing task into local files:**

```bash
mechanic tasks list --verbose
mechanic tasks pull <remote-task-id>
```

This creates one local JSON file in `tasks/` and records the link to the matching task in Mechanic. Use this when you want to start with a specific task.
The task list also shows each task's configured Shopify API version, which is
useful when deciding which tasks may need an API version review.

**Bootstrap the repo with every task in the shop:**

```bash
mechanic tasks pull
```

Running `tasks pull` without a task selector pulls every task for the shop. Use this when you are intentionally setting up a Git repo for all of a shop's tasks.

**Start from a new local task:**

```bash
mechanic tasks new order-tagger
```

This creates a starter task in `tasks/order-tagger.json` and `tasks/order-tagger/`. Nothing is created in Mechanic until you publish.

For most commands, the simplest selector is the local task slug, like `order-tagger`. The CLI also accepts a task JSON file, helper folder, or linked remote task ID. If a slug matches more than one local file, the CLI will ask for the full `tasks/<name>.json` path.

Task names and local file names are related, but they are not the same thing. When the CLI first pulls or creates a task, it uses the task name to choose a readable local slug like `order-tagger`, which becomes `tasks/order-tagger.json`.

If you rename the task in Mechanic, the next pull keeps the existing local file name and updates the `name` field inside the JSON. If you rename the local JSON file or helper folder by hand, the task may appear unlinked. Prefer keeping local filenames stable, and run `tasks status` after renaming anything.

{% endstep %}
{% endstepper %}

## Edit, preview, and publish one task

{% stepper %}
{% step %}

### Choose a task

Pick a task file from `tasks/`, or run:

```bash
mechanic tasks list --verbose
```

`--verbose` shows remote task IDs, linked local files, configured Shopify API
versions, and sync details.

To start from scratch instead, create a new blank local task:

```bash
mechanic tasks new order-tagger
```

This creates a blank starter task in both `tasks/order-tagger.json` and `tasks/order-tagger/`. You can use it any time in an initialized CLI project; it does not require a fresh repository. Nothing is created in Mechanic until you publish, and the command will not overwrite existing local task files unless you pass `--force`.

{% endstep %}
{% step %}

### Unbundle it for editing

If you pulled an existing task and only have the JSON file, unbundle it before editing Liquid or docs:

```bash
mechanic tasks unbundle order-tagger
```

This creates a helper folder:

```text
tasks/
  order-tagger.json
  order-tagger/
    task.json
    script.liquid
    docs.md
    subscriptions.liquid
```

Tasks created with `tasks new` already have this helper folder, so you can edit them without running `tasks unbundle` first.

{% endstep %}
{% step %}

### Edit and bundle

Edit the helper files, then bundle them back into the JSON file:

```bash
mechanic tasks bundle order-tagger
```

{% endstep %}
{% step %}

### Check status

Check where things stand:

```bash
mechanic tasks status
```

This checks local files and task links, so you can see whether a task is ready or needs bundling. For smaller projects, it also checks the current linked tasks in Mechanic. For larger projects, repo-wide status stays local to avoid hundreds of API calls; pass a task selector when you want to check one task's remote state:

```bash
mechanic tasks status order-tagger
```

If a helper folder has changes that have not been bundled, the CLI will stop before publishing and tell you what to run. Use `--local` when you explicitly want to skip remote checks.

{% endstep %}
{% step %}

### Preview locally

`tasks preview` sends the local task content to Mechanic's preview engine without saving it. It reports validation errors, previewed actions, and Shopify permissions detected by the previewed paths. Missing Shopify permissions are approved in the Mechanic app after publishing or enabling the task.

```bash
mechanic tasks preview order-tagger
```

Use `--verbose` if you want the terminal to show event, task run, and action run details without switching to JSON output:

```bash
mechanic tasks preview order-tagger --verbose
```

To check a specific case, add [expected outcomes](../core/tasks/previews/events.md#check-what-your-task-would-do) to your task’s preview events. The task JSON in that example is ready to use. Save it as `tasks/pos-engraving.json` in your configured project. From your local fish terminal, run either command to preview the same file.

```fish
mechanic tasks preview pos-engraving
mechanic tasks preview pos-engraving --json
```

With CLI 0.2.2 or later, the terminal compares **Expected** and **Proposed** actions for each checked event. The paid POS order should propose one email. The cancelled and online orders should propose none. Remove the cancellation check in the Liquid and only the cancelled case should show `mismatch`. Restore the condition before continuing.

| Exit code | Task preview result |
| --- | --- |
| `0` | The preview passed. An event without an expectation can still appear in a successful preview. |
| `1` | A run failed, an expectation differed, a checked event didn’t run, or the API didn’t confirm every requested local check. |
| `2` | The task or its expectations were invalid. Correct the validation errors and preview again. |

Use `--json` to inspect the [per-event results](mechanic-task-sync-api.md#checking-preview-results). The CLI also checks that a successful response confirms every expectation supplied locally or via `--stdin`. Use `--remote` to preview the saved task on the shop. In that case, only the server knows which expectations were saved.

If the request was rate limited, wait for the indicated delay before retrying. A rate limit gives you no result for the draft. Review verbose or JSON output for private data before sharing it.

`tasks preview --stdin` reads task JSON from stdin instead of local files. See [AI and agent workflows](mechanic-cli.md#ai-and-agent-workflows) for editor and automation use.

{% endstep %}
{% step %}

### Review the diff

`tasks diff` compares the version currently saved in Mechanic with your local
file. In diff output, `-` is Mechanic and `+` is your local file.

If only your local file changed, continue to the publish preflight. If Mechanic
changed and your local file has not, pull normally to bring the Mechanic version
into your repo. If both changed, reconcile the changes first when you can.

When you intentionally need one version to replace the other, the command tells
the CLI which version to keep:

```bash
mechanic tasks pull <remote-task-id> --force
mechanic tasks publish order-tagger --force
```

`pull --force` keeps the current Mechanic version. `publish --force` keeps your
local file.

```bash
mechanic tasks diff order-tagger
```

{% endstep %}
{% step %}

### Check the publish plan

`tasks publish --dry-run` is a publish preflight. It checks whether publishing would be safe, including helper-folder drift and remote conflicts, then prints what would create, update, stay unchanged, or stop before writing anything to Mechanic.

```bash
mechanic tasks publish order-tagger --dry-run
```

{% endstep %}
{% step %}

### Publish intentionally

`tasks publish` writes the selected local task to Mechanic. If the task is already enabled, the newly published version is live for future runs immediately. Publishing does not turn enabled tasks off or disabled tasks on.

New tasks are created disabled, so you can review and enable them in the app when they are ready.

```bash
mechanic tasks publish order-tagger
```

After publishing, open the task in Mechanic to review the saved version:

```bash
mechanic tasks open order-tagger
```

In Mechanic, confirm the saved version, approve any Shopify permissions if prompted, and enable the task if it was newly created. Existing enabled tasks keep running with the published version.

{% hint style="warning" %}
Use `publish --force` only when you intentionally want the local file to replace changes made in Mechanic or another checkout. The default workflow is designed to stop before stale local files overwrite newer remote changes.
{% endhint %}

{% endstep %}
{% endstepper %}

## Review a task on staging

This pilot requires a staging build with `--review` and an approved staging shop. Each client sends the complete task to Mechanic for preview. Your edits stay in that client until you save. Switching between Ask Mechanic, the CLI and MCP requires a fresh preview.

Add [preview events](../core/tasks/previews/events.md#check-what-your-task-would-do) with synthetic inputs for every subscription. Set `expected_actions` on each example. For a POS engraving task, expect one email to the workshop for a qualifying order and `{}` for a cancelled order. Keep those examples intact while fixing the script.

In Ask Mechanic, choose **Review task** on a completed task answer or **Preview and test a task** to paste JSON. Look over the proposed changes, checks and permissions before choosing **Save disabled**. Closing the panel discards your edits.

With MCP, use `preview_task` to test the full task. Ask for `save_task_disabled` with the exact task returned by the passing preview and the same target. Confirm in the client’s form. If the client cannot show a confirmation form, review the task again in Ask Mechanic.

For the CLI, use a private token file readable only by its owner. In a local fish terminal, substitute the approved staging domain, absolute file path and task file.

```fish
begin
    set -lx MECHANIC_TASK_AUTHORING staging
    set -lx MECHANIC_SHOP_DOMAIN example.myshopify.com
    set -lx MECHANIC_API_TOKEN_FILE /absolute/private/path/staging-token
    mechanic tasks preview tasks/engraving.json --review --json
    and mechanic tasks publish tasks/engraving.json --review --dry-run --json
end
```

The dry run shows the task as Mechanic would save it. Keep this output private. To save, run `mechanic tasks publish tasks/engraving.json --review` inside the same block, review the new preview, permissions and full task, then enter the confirmation code yourself. Saving creates a **disabled task**. To replace an existing disabled task, add `--task-id` with its UUID to each command. Omitting the ID always requests a new task, even for a linked file. This workflow leaves project links unchanged.

You can use a helper directory instead of a JSON file. The staging commands verify the shop independently of project credentials. For a changed or expired review, check the current task and preview again. Wait for the indicated delay on HTTP 429. If a save was interrupted, check Mechanic before trying again.

## Review Forms and Functions on staging

Use the pilot build for these commands. A Form keeps its synthetic test cases in a separate JSON file. A Function includes its test carts. Keep inputs fictional and preserve expected results when fixing a failed example.

Run these local fish commands to inspect the available guides and test files offline.

```fish
mechanic tasks guide
mechanic forms guide --family manufacturing-stage
mechanic forms validate stage.json
mechanic forms preview stage.json --cases stage.cases.json --json
mechanic functions guide --family payment
mechanic functions validate payment.json
mechanic functions preview payment.json --json
```

To review new drafts on a pilot shop, run these commands inside the staging environment block above.

```fish
mechanic forms save-draft stage.json --cases stage.cases.json --review --dry-run --json
mechanic functions save-draft payment.json --review --dry-run --json
```

Remove `--dry-run --json` to review and confirm in a terminal. **Keep `--review` on both commands.** The existing `functions save-draft` command without this flag follows the normal project workflow. The reviewed commands always create a new inactive item, even for a linked file. They leave project links unchanged. Verify the shop, selections, effects and checks before confirming. A match on imported examples still needs checkout verification with the shop's own products.

Use the app builder for connected resources or edits. After a timeout, inspect saved items before starting a new review. A Form cannot create a receiving Task or connect a webhook through this workflow. No publication or activation occurs.

### Confirm a live change on staging

Saving and going live require separate decisions. Use this pilot only on an approved staging shop. You need the saved item's UUID. In the local fish block above, add `set -lx MECHANIC_ACTIVATION staging` alongside the existing staging settings. Choose **one** command and append `--dry-run --json` for a summary without changing anything.

| Item | Go live | Reverse |
| --- | --- | --- |
| Task | `mechanic tasks enable ID` | `mechanic tasks disable ID` |
| Form | `mechanic forms publish ID` | `mechanic forms unpublish ID` |
| Function | `mechanic functions activate ID` | `mechanic functions deactivate ID` |

Each command starts a fresh review. In a private terminal, omit both flags to see the full saved definition and warnings. Check the shop, ID, version and effects before entering the requested phrase yourself. Press Return to cancel. A review lasts five minutes. Piped and JSON output is limited to dry runs and omits the definition and approval token. Never use a script to answer the prompt.

Enabling can send emails or modify real data. Publishing makes the Form available on configured surfaces. Activation can change checkout. Inspect connections, products, permissions and examples before proceeding. A reversal cannot undo completed actions, submissions or orders. After any timeout or pending result, inspect Mechanic and the Shopify publication history before starting another review. Never fall back to `functions publish`, which is a separate project workflow.

## Before publishing

For a normal task change, this is the confidence loop:

```bash
mechanic tasks status order-tagger
mechanic tasks preview order-tagger
mechanic tasks diff order-tagger
mechanic tasks publish order-tagger --dry-run
```

Use `tasks open` to jump from a local task file, helper folder, slug, or remote task ID to the task in Mechanic:

```bash
mechanic tasks open order-tagger
```

## Find incoming webhook topics

Before removing a task subscription such as `user/stock/received`, check whether an external service can trigger it. From the initialized project, run:

```sh
mechanic webhooks list
```

Look for the subscription's topic in the **Event topic** column. **Source name** is the name configured on the webhook. Use `mechanic webhooks list --json` in a script to get the configured `shop_domain` and a `webhooks` array. Both formats fetch every page before printing the list. The CLI escapes bidirectional text controls for display. A JSON parser recovers the original source name.

The list covers enabled [incoming Mechanic webhooks](webhooks.md). A task or a [custom Shopify webhook](shopify/custom-webhooks.md) can also produce a `user/...` event, so a topic missing from this list can still be in use.

## Monitor queue lag

`shop status` shows the shop's current Mechanic queue and backlog: running
runs, waiting runs, queue lag, and the tasks, actions, or event topics that are
contributing to the wait.

Use it when you want to monitor whether a shop is falling behind:

```bash
mechanic shop status
```

For external monitoring tools, use JSON output from a scheduled job and alert on
waiting runs or queue lag:

```bash
mechanic shop status --json
```

This can be used with a service like Cronitor, UptimeRobot, Better Stack, or
your own monitoring system. It is not required for publishing task changes.
For integrations that prefer direct HTTP requests, use
[`GET /v1/shop/status`](mechanic-task-sync-api.md) with a Mechanic API token.

## Review Shopify API deprecations

`shop deprecations` shows unresolved Shopify API deprecations reported by tasks
in the configured shop:

```bash
mechanic shop deprecations
```

Use it when you want to find tasks that are still calling deprecated Shopify API
surfaces. The output includes the task's configured Shopify API version, the API
version seen in the deprecated request, the request path, and the last time
Mechanic saw it.

To focus on one linked task, pass the same task selector you would use for
preview, diff, or publish:

```bash
mechanic shop deprecations order-tagger
```

Use `--json` when a script, agent, or dashboard needs structured output.

## Function drafts

Function commands require Mechanic CLI 0.2.0 or later. Run `mechanic --version` to check your version.

### Start with a new rule

Save an [AI-authored rule](../resources/tutorials/write-a-function-with-ai.md) or a builder export as a JSON file in your project. These examples use `functions/offer.json`. You can choose your own filename and use that path in the commands below. You can check its format and preview its saved carts offline. Look at the expected and actual outcomes for each cart. **Inputs only** means the cart has no expected result to compare. If an expected result changes or the engine cannot evaluate it, preview exits with a failure. Open the cart in the builder to inspect the conditions and inputs.

In your local fish terminal:

```fish
mechanic functions validate functions/offer.json
mechanic functions preview functions/offer.json
```

To save the rule to a shop, [create an API token](#create-an-api-token) and [initialize the project](#initialize-the-project) for a shop with Functions access. Run these commands from the folder containing `mechanic.json`:

```fish
mechanic functions save-draft functions/offer.json
mechanic functions open functions/offer.json
```

Saving a new file creates a draft. In Mechanic, select any required shop products or collections and check your results. Grant Shopify permissions there when you’re ready to publish.

### Edit a rule that’s already in Mechanic

In your local fish terminal, run `mechanic functions list` and copy the ID of the draft you want to edit. Replace `DRAFT_ID` with that ID:

```fish
mechanic functions pull DRAFT_ID
```

By default, the CLI saves the draft as `functions/<draft-id>.json` and prints the path. To choose your own folder and filename instead, use the optional `--out` flag with an unused path inside your project:

```fish
mechanic functions pull DRAFT_ID --out functions/wholesale-payments.json
```

Edit the file you pulled. In the commands below, replace `functions/DRAFT_ID.json` with the path the CLI printed. Compare your edits with the saved draft, preview them with the shop’s selections and saved carts, then validate and save.

```fish
mechanic functions diff functions/DRAFT_ID.json
mechanic functions preview functions/DRAFT_ID.json --shop
mechanic functions validate functions/DRAFT_ID.json --shop
mechanic functions save-draft functions/DRAFT_ID.json
```

The CLI keeps a link between the file path and the shop draft. Keep using that path for edits. To resolve a conflict with an edit made in the builder, pull the current version to a second file. Apply your intended edits there, then diff and save that file.

### Publish a saved revision

Publish from the builder when you’re ready. On shops separately enabled for CLI publishing, `mechanic functions publish functions/offer.json --dry-run` checks the saved revision and its carts. Running the command without `--dry-run` checks the shop’s CLI publication access and Shopify permissions, then submits that revision to Shopify. After an interrupted response, retry from the same project and file before editing the rule, or open its publication history in Mechanic to see what Shopify confirmed. The **Live checkout** section shows whether that Function is active now.

## Manage shop globals and secrets

The CLI can also manage [shop globals and secrets](globals-and-secrets.md).

Globals are visible JSON values. They can be pulled into a repo-safe file:

```bash
mechanic globals pull
```

This writes `mechanic.globals.json` by default. The file may be committed to Git, reviewed, and shared with the task repo.

If the output file already exists and differs, `globals pull` stops before overwriting it. Use `--force` only when you mean to replace the local file:

```bash
mechanic globals pull --force
```

To push globals from a file:

```bash
mechanic globals push --dry-run
mechanic globals push --force
```

`globals push` validates the file before writing anything to Mechanic. It updates listed keys and does not delete remote globals that are missing from the file. If an existing remote global has a different value, the command stops unless you pass `--force`.

For one-off global changes:

```bash
mechanic globals list
mechanic globals set warehouse_id --json '"main"'
mechanic globals set shipping_rules --json '{"regions":["CA","US"]}'
mechanic globals delete warehouse_id --force
```

Secrets are write-only. The CLI lists secret metadata, but never prints secret values and never creates a secrets file.

```bash
mechanic secrets list
mechanic secrets set api_token
mechanic secrets set api_token --value-env API_TOKEN
printf %s "$API_TOKEN" | mechanic secrets set api_token --from-stdin --force
mechanic secrets delete api_token --force
```

`secrets set --from-stdin` preserves exact stdin content, including leading or trailing whitespace and trailing newlines. `secrets set --force` is required when replacing an existing secret. Deleting or replacing a secret can break tasks until they are updated.

## Git and GitHub Actions

You can commit `mechanic.json`, `.mechanic/links.json`, and `tasks/` to Git. This gives your task changes history, review, and rollback.

Once the local workflow is working, the CLI can generate optional GitHub Actions:

```bash
mechanic github init
```

Local CLI usage works without GitHub Actions. If you add them, the generated
workflows can validate task files on pull requests, run a manual dry-run/deploy,
and open a sync-back PR for changes pulled from Mechanic. After a deploy, the
workflow also opens or updates a sync-state PR so `.mechanic/links.json` and
task hashes stay current.

`mechanic github init` creates:

```text
.github/workflows/mechanic-validate.yml
.github/workflows/mechanic-deploy.yml
.github/workflows/mechanic-sync-from-app.yml
```

Pull request validation does not need a Mechanic token. Deploy and sync
workflows do. Store that token as a GitHub secret named `MECHANIC_API_TOKEN`.

{% hint style="warning" %}
Only add deploy or sync workflows to repositories maintained by people you trust. Those workflows use `MECHANIC_API_TOKEN`, which can read, preview, and publish tasks for the shop, and can manage globals and secrets through the v1 API.
{% endhint %}

The sync-from-app workflow is update-only in this version. It does not delete local files for tasks deleted in Mechanic. Generated GitHub workflows do not sync `mechanic.globals.json` automatically; add that explicitly if your repo needs it.

## AI and agent workflows

The CLI pairs well with AI coding tools:

* Use [Mechanic MCP Server](mcp.md) so your assistant can search Mechanic docs and task library examples.
* Use [Mechanic Agent Skills](agent-skills.md) so your assistant knows how to write Mechanic tasks.
* Use the CLI to preview, diff, dry-run, and publish the task files the assistant edits.

For agent-friendly output, many commands support machine-readable or automation-friendly flows, such as:

```bash
mechanic tasks preview order-tagger --json
```

Editors and other tools can preview in-memory task content without writing it to disk first. `tasks preview --stdin` reads task JSON from stdin. Pass a task selector to preview the piped content in that linked task's context, or omit the selector to preview it as a new unlinked task:

```bash
cat build/order-tagger.json | mechanic tasks preview order-tagger --stdin --json
```

`--stdin` treats the piped content as the source of truth, so it skips the stale helper directory check. It uses the same [preview checks and exit codes](mechanic-cli.md#preview-locally) as a local task file.

When a `--json` command fails before producing its normal output (auth problems, network failures, rate limits), it prints a JSON error envelope to stdout instead, with exit codes unchanged:

```json
{ "error": { "message": "Mechanic API rate limit exceeded.", "status": 429, "retry_after_seconds": 7 } }
```

With `--json`, stdout is a single JSON document containing either the command output or this error envelope. Editors and automation share the shop’s [preview limits](mechanic-task-sync-api.md#rate-limits-and-errors). Wait for a pause in typing, keep one request in flight and retry only the latest draft after `retry_after_seconds`.

## Writing guides and offline checks

Check `mechanic --version` and `npm view @lightward/mechanic-cli version` for the installed and published versions. The following examples require CLI 0.3.0 or later. If the registry still shows an older version, use the app until the update is available.

In your local fish terminal, run these commands to read the guides. No shop token is required.

```fish
mechanic tasks guide --section core
mechanic forms guide
mechanic functions guide
```

For a Form, use a portable definition and a separate JSON file of synthetic answers with expected results. A Function includes its test carts. With those files in the current folder, run these checks in your local fish terminal.

```fish
mechanic forms validate form.json
mechanic forms preview form.json --cases cases.json
mechanic functions validate function.json
mechanic functions preview function.json
```

Check each expected result. A valid file can still lack test coverage. These checks run locally. A connected `mechanic tasks preview` sends the Task to Mechanic. Review the diff and dry run before publishing. The separate staging review and activation commands are unavailable on production shops.

## Optional automation summaries

CLI 0.3.0 or later supports a read-only lookup by exact name. In a connected project, `mechanic tasks list` and `mechanic tasks pull` use ordinary API token permissions independently of this feature. Pulling Tasks can write source code and settings to disk. Keep those files private.

The owner can turn **Automation access** on or off in **Settings → General → Ask Mechanic**. It starts off for each shop. Turning it off blocks new automatic lookups by exact name in Ask Mechanic, CLI and MCP. Staff can still explicitly share one Task from the [in-app Task list](../app/ask-mechanic.md) in a new chat. It cannot recall earlier results. Your AI client may keep what it receives. The setting does not restrict the token’s other API permissions.

Use macOS or Linux, or keep the token inside the Linux filesystem on WSL. Set the following only for the trusted process that needs them.

* `MECHANIC_AI_ACCESS` set to `production`
* `MECHANIC_SHOP_DOMAIN` set to the exact shop domain, such as `example.myshopify.com`
* `MECHANIC_API_TOKEN_FILE` set to the absolute path to a regular file outside your project containing only the token. The file must belong to the current user with no access for other users, for example mode `0600`. Use a direct path without a symlink.

Keep the token out of chat, project files and command arguments. Do not combine this setup with staging or endpoint overrides. Remove the settings and restart the process to disconnect it. A name must identify one saved automation. Summaries exclude code, configured values, submissions, event data and runs. See [what the owner controls](../app/ask-mechanic.md#asking-about-a-saved-automation).

After configuring the three settings, run these examples in your local fish terminal. Replace each example with the exact saved name. The first command checks permission without requesting a summary.

```fish
mechanic ai access --json
mechanic ai access --kind task --name "Order tags" --json
mechanic ai access --kind form --name "Repair request" --json
mechanic ai access --kind function --name "Trade discount" --json
```

If the result says access is disabled, the owner decides whether to enable it in Mechanic. The CLI cannot grant permission. You can use the offline guides either way.

## Related

* [API tokens and task sync API](mechanic-task-sync-api.md)
* [Import and export](../core/tasks/import-and-export.md)
* [Previews](../core/tasks/previews/)
* [Mechanic MCP Server](mcp.md)
* [Mechanic Agent Skills](agent-skills.md)
