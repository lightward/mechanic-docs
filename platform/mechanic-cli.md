---
description: Edit Mechanic tasks locally, preview changes, and sync them with your shop.
---

# Local development with the Mechanic CLI

Using Claude Code, Codex, Gemini CLI or another coding tool? [Build and test a wholesale order alert](../resources/tutorials/build-a-task-with-claude-code-or-codex.md) or [investigate a failed Task by event ID](../resources/tutorials/debug-a-task-with-claude-code-or-codex.md).

Use the CLI from your terminal or a coding assistant that can run terminal commands to write, test and debug Tasks. For a new project, [install the CLI](#set-up-a-local-task-project) and sign in personally through Shopify. Connected features require CLI 0.4.0 or later and a shop where they are enabled.

> Run `mechanic start --shop example.myshopify.com --json` with my shop domain. Give me the Shopify link, wait for approval, then help me test one Task without saving.

Check the shop, your account and the request name. **Connect with publishing access** allows this tool to read private event history and publish Tasks directly for up to 24 hours. Tell the assistant when you approve. It repeats the same command to finish. The CLI keeps separate connections for Claude Code and Codex when it detects them. Other tools, including Gemini CLI, use the terminal connection by default.

**Returning to a project?** Run `mechanic start` in the same tool. It reuses working personal access or gives you a new link after expiry. Existing project files, shop tokens and CI jobs keep working. No migration is required.

For just one failure, [start on the event](#investigate-an-event) to share a workflow without granting publishing access.

For a new Task, choose between a [direct publish](#check-the-publish-plan) and [Shopify review](#review-a-new-task-in-shopify). Both create the Task disabled. A temporary event investigation alone cannot publish.

## Why has a Task been failing this week?

In a personally connected project, ask your assistant *“Why has Wholesale dispatch been failing this week? How often? Show me the evidence.”* When you approve the connection in Shopify, the device gains access to the shop’s retained events, including private data, alongside Task publishing access. Older connections need one fresh approval. Shop API tokens cannot read events.

In your local fish terminal, replace the Task name with yours.

```fish
mechanic events history --task "Wholesale dispatch"
mechanic events history --task "Wholesale dispatch" --messages --json
```

The first command counts retained runs over the last seven days. Each failed run counts once even if several actions failed. The second groups runs by the first error excerpt, up to 500 characters. Inspect the examples before deciding why it happened. A successful Task render can still produce a failed action.

Use `--since` and `--until` for a specific period. Dates begin at midnight UTC and the end is exclusive. Summaries stop at 10,000 runs and flag partial coverage. Narrow the dates or continue with `--cursor`. Use `--runs` for individual Task runs, or omit `--task` to page through event summaries across the shop.

For a specific example, use `mechanic events show <event-id> --logs`, `mechanic events result <action-run-id>`, `mechanic events result <task-run-id> --task-run` or `mechanic events data <event-id>`. Results and errors can include customer data or secrets. Your AI tool may retain what it reads. Share only what the investigation needs. A temporary development session stays within its approved workflow. It does not gain access to shop history.

## Investigate an event

**Already in a project?** Ask “What happened on Mechanic event 9361e8cf-c3a1-4c29-bf85-3fd35ac9fc54? Check related events too.” Replace the example with your event ID. The CLI knows the shop from the project. With personal access, it can check that event immediately. For access to one workflow, `mechanic investigate <event-id> --json` gives you a limited Shopify approval link. Outside a project, use the full event link.

To investigate directly with personal access, replace the example ID in your local fish terminal.

```fish
set event_id 9361e8cf-c3a1-4c29-bf85-3fd35ac9fc54
mechanic events trace $event_id --json
mechanic events show $event_id --logs --json
```

Compare each Task run with its actions. A Task can render successfully and still have a failed HTTP action. Use `mechanic events result <action-run-id> --json` to check the response. A child event with no recorded result is still unconfirmed.

**Starting from the app**

1. Open the event in Shopify and choose **Copy prompt for Claude Code or Codex**. Paste it in a private workspace. The copied prompt can run a specific CLI version using `npx` with Node.js 22 or later. You don’t need a global install, a skill, MCP or a shop token.
2. Open the link your assistant gives you. In Shopify, check the shop, event, requesting tool and access. Summaries include sample data. Share only the additional logs, Task code or test data you need. Your assistant can retain the results. Choose **Start session**, then reply “approved” in the same chat. There’s no code to copy. The review link lasts five minutes. The approved session lasts up to 30 minutes.
3. Ask what ran, what failed and what’s still unknown. If a fix is needed, ask to test the original and proposed scripts with the same recorded event. Review the proposed actions. No actions run during a test. If the first session only includes summaries, ask for a new review of the additional access.
4. To save a fix, open the separate review link. Check the Task, enabled state and script diff. **Apply changes** edits the existing Task. A disabled Task stays disabled. An enabled Task uses the edit for future runs.

**Coming back later.** Paste the event prompt again. If access expired, follow the fresh Shopify link in the same tool. Claude Code and Codex can each have their own session. End the one you’re finished with. If Shopify access was removed, ask your shop administrator for help.

**Working from a terminal.** With the CLI installed, run this in a local fish terminal, replacing the quoted example with your event link.

```fish
mechanic investigate --standalone "https://admin.shopify.com/store/example/apps/mechanic/events/9361e8cf-c3a1-4c29-bf85-3fd35ac9fc54" --json
```

Standalone investigation can start outside a project. For follow-up commands such as `mechanic dev status` or `mechanic dev propose`, use a project for that shop in the same tool. In an empty private folder, run `mechanic init --shop example.myshopify.com --offline` to create one without requesting publishing access. If you used the copied prompt without installing the CLI, replace `mechanic` in these commands with `npx --yes --ignore-scripts @lightward/mechanic-cli@0.4.0`.

**Restoring the script.** Keep the original privately. Check for intervening edits, then request a new review of the reverse diff against the current version. Restoring the script cannot retract sent emails, cancel scheduled events or reverse Shopify writes.

### Follow a workflow in progress

For “what happened?”, read the trace. Already linked child events are included. If you’re trying the order again or waiting for a callback, tell your assistant. It can offer **Follow new events in this workflow** in Shopify. You decide whether to include new children. A separate retry that starts a new workflow needs its own event ID.

In a local fish terminal in the shop’s project, replace the example ID and request access to this workflow.

```fish
mechanic dev start --event 9361e8cf-c3a1-4c29-bf85-3fd35ac9fc54 --follow
```

Check **Follow new events in this workflow** before choosing **Start session**. Once connected, run this in the same local fish terminal to watch for a minute.

```fish
mechanic events trace --watch --seconds 60
```

The CLI checks every five seconds. No updates means no change was observed during that minute. Check the last status before assuming a run finished. One approval covers newly linked children during that session, subject to the trace limits. Watching stops after a minute. Run `mechanic dev stop` to end access.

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

<a id="create-an-api-token"></a>

### Choose shop access

For regular Task development, use your own Shopify account. If you only want local files, add `--offline` to the setup command below. Existing [shop API tokens](mechanic-task-sync-api.md#api-tokens) remain available for trusted automation. They can’t read events.

{% endstep %}
{% step %}

### Initialize the project

In a local fish terminal, replace the example domain with your shop.

```fish
mkdir example-mechanic-tasks
cd example-mechanic-tasks
mechanic start --shop example.myshopify.com
```

Review the link in Shopify and repeat the last command after approval. If you already use a shop token, stay in the same folder and tool. Leave the token and your shell settings alone. The assistant can run `mechanic start --json` right there. Each tool gets its own personal connection. Ordinary sync keeps using the shop token. Event reads and previews with `--from-event` never fall back to it. With both present, `mechanic auth logout` disconnects personal access and keeps the shop token. Older personal connections can renew history access with `mechanic auth login --json`.

If a previous investigation is still saved, paste the event link to resume. When you’re done with that investigation, run `mechanic dev stop` and then `mechanic start` to work personally.

{% endstep %}
{% step %}

### Choose how to start

A new local Task stays in your project until you choose to save it to Mechanic.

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

### Review a new Task in Shopify

You can stay in your coding tool for writing and testing. To review the result in Shopify, ask “Test this new Task and give me the Shopify review link. Don’t save it.” Or use your personal connection to run:

```sh
mechanic tasks preview order-tagger
mechanic tasks propose order-tagger --json
```

Use an unlinked file or helper directory. Include passing `expected_actions` for every Preview Event, including `{}` for cases that should do nothing. Cover every subscription. Check the shop and request name, then open the link within five minutes using the same Shopify account. Inspect the examples, Liquid and settings. **Save disabled** creates one Task. **Decline** creates nothing. Enabling is a separate decision in Mechanic.

After deciding, use `mechanic tasks propose --status <review_id> --json`. The original file stays unlinked. Pull the saved Task by its returned ID before editing it again. If the result has expired, check the Task list before proposing it again.

Prefer to save directly? Run `mechanic tasks publish order-tagger --dry-run` and review the output. With permission to write, `mechanic tasks publish order-tagger` creates the new Task disabled. Choose one save method per Task. A review link is optional. It does not restrict the direct publishing rights you granted when connecting the CLI. If you want review only, tell your assistant to stop at the link.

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

To save the rule to a shop, [create an API token](mechanic-task-sync-api.md#api-tokens) and [initialize the project](#initialize-the-project) for a shop with Functions access. Run these commands from the folder containing `mechanic.json`:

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
