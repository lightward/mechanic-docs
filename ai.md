---
description: "Use AI tools to write, preview, diff, and publish Shopify automation tasks in Mechanic \u2014 CLI, MCP server, Agent Skills, and Sidekick."
---

# 🤖 Using AI with Mechanic

Using Claude Code, Codex, Gemini CLI or another coding tool? [Build and test a wholesale order alert](resources/tutorials/build-a-task-with-claude-code-or-codex.md) or [investigate a failed Task by event ID](resources/tutorials/debug-a-task-with-claude-code-or-codex.md).

{% hint style="info" %}
Open [Ask Mechanic](app/ask-mechanic.md) inside the app for help from Claude by Anthropic. Ask on Learn for answers with public documentation links. The public assistant has no connection to your shop.

For developers writing tasks, Mechanic also offers dedicated AI tools:

* **[Mechanic CLI](platform/mechanic-cli.md)** — preview, diff, and publish local task files safely
* **[Mechanic MCP Server](platform/mcp.md)** — connect your AI coding tool to the task library and docs
* **[Mechanic Agent Skills](platform/agent-skills.md)** — install task-writing expertise into your AI coding tool
* **[Mechanic Sidekick Skill](platform/sidekick.md)** — write tasks with Shopify's built-in AI assistant
{% endhint %}

{% hint style="warning" %}
Mechanic support covers the platform and tasks from the [task library](resources/task-library/). AI-generated tasks are [custom tasks](custom.md), and our support for custom tasks is limited to platform-level issues. For help with custom task logic, ask in the [Mechanic Slack community](resources/slack.md) or hire a developer through [partners.mechanic.dev](https://partners.mechanic.dev/).
{% endhint %}

***

## AI tools for Mechanic

### Ask Mechanic (in-app)

Choose **Chat** or **Terminal** to describe a Task, Form or Function. Ask for examples that should pass and examples that should fail, then check the results before saving. For example, “Draft a repair request Form and test what happens when the order number is missing.”

Choose **Show my Tasks** to browse privately inside Mechanic. Confirm one Task to share its saved structure in a fresh chat, even with [Automation access](app/ask-mechanic.md) off. This setting lets the shop owner enable automatic lookups by exact name in ordinary chat, CLI and MCP. It starts off. Anything you type, paste or include with a question can still go to Claude. Keep personal data and credentials out of examples. An ordinary question about an event shares only its topic if you choose to include it. [Investigating a failure](#investigate-a-failed-event) requires separate approval.

For a cart or checkout rule in Mechanic, give an external assistant the schema from the builder, then import and test its draft in Mechanic. [Write a Function with your AI assistant](resources/tutorials/write-a-function-with-ai.md).

### For developers

The **[Mechanic CLI](platform/mechanic-cli.md)** gives AI and agent workflows a safe local loop: pull task files, edit them in a repo, preview local changes, review diffs, and publish intentionally. Use it when an assistant is making changes that should be checked before they reach Mechanic.

The [MCP server](platform/mcp.md) searches public guides and library Tasks locally. Starting with MCP 0.3.0, these copies update automatically by default. The CLI and MCP include offline writing guides and local Form and Function checks. For a local project, choose [how to connect](platform/mechanic-cli.md#choose-shop-access) before pulling Tasks. The optional summary tools in both clients use the same owner setting as Ask Mechanic. Check the [CLI](platform/mechanic-cli.md#optional-automation-summaries) and [MCP](platform/mcp.md#optional-automation-summaries) version requirements first.

For day-to-day Task work, start with the CLI and personal Shopify sign-in. Skills can guide your assistant. MCP is optional.

The **[Shopify Dev MCP Server](platform/shopify-dev-mcp.md)** is also worth adding — it gives your AI assistant direct access to Shopify's GraphQL schema and query validation.

If you're working in Shopify Admin, the **[Sidekick skill](platform/sidekick.md)** brings Mechanic task-writing expertise directly into Shopify's built-in AI assistant.

***

<a id="build-a-task-from-claude-code-or-codex"></a>

## Build a Task with your own AI

Use the [Mechanic CLI](platform/mechanic-cli.md#set-up-a-local-task-project). Have your assistant run `mechanic start --shop example.myshopify.com --json` with your shop domain. Check the Shopify link before granting private history and publishing access. Then give it a rule and an example that should do nothing.

> When a new wholesale order totals at least $500 USD, email ops@example.invalid with the order number. Skip cancelled orders. Show me what happens at $500 and $499.99. Don’t save or send anything.

Check the proposed recipient, subject and action counts. A successful preview does not deliver an email. When you’re satisfied, choose one way to save.

* **Stay in your editor.** Ask for the [publish plan](platform/mechanic-cli.md#check-the-publish-plan). If it looks right, tell your assistant to publish just that Task with your existing write access.
* **Review in Shopify.** With a personal CLI connection, ask for a [new Task review link](platform/mechanic-cli.md#review-a-new-task-in-shopify). Check the request name, tests, Liquid and settings. Choose **Save disabled** or **Decline**.

Both paths create new Tasks disabled. Enable the Task separately when you’re ready. The review link is optional and does not remove direct publishing rights. For existing Tasks, check whether they’re enabled before applying a change.

## Investigate a failed event

Open the event in Mechanic. If investigations are available for your shop, choose **Ask why this failed** to stay in [Ask Mechanic](app/ask-mechanic.md#investigate-a-failed-event), or **Copy prompt for Claude Code or Codex** to [work in your editor](platform/mechanic-cli.md#investigate-an-event). Review what you’re sharing before you start.

> Why didn’t the wholesale team get an email for this order? Follow the related events. Show me where it stopped and what you can prove. Test a fix for guest and registered buyers. A retail order should send nothing. Stop at the diff.

Look for the failed step, the evidence and any unanswered questions. A pending email action doesn’t establish delivery. Compare the original and proposed scripts on the same examples. A test shows what the Task would request. It sends no email.

If you want the fix, review the exact script change in Shopify. Applying it to an enabled Task affects future runs immediately. It won’t retry the failed order.

For a pattern across many orders, ask [why a Task has been failing this week](platform/mechanic-cli.md#why-has-a-task-been-failing-this-week). A personal connection gives that device access to private event history and Task publishing. Choose a temporary investigation when you only need one workflow.

## Tips for working with AI

When you’re writing a task with an AI assistant, check the following.

* **Start from the task library.** Search [tasks.mechanic.dev](https://tasks.mechanic.dev/) for an existing task that's close to what you need. Modifying a working task is faster and more reliable than starting from scratch.
* **Check subscriptions.** Make sure the task subscribes to the right event topics. A task that listens to `shopify/orders/create` won't fire on order updates.
* **Use native Shopify subscriptions by default.** Most Shopify-triggered tasks should subscribe to regular `shopify/...` topics. Use [custom Shopify webhooks](platform/shopify/custom-webhooks.md) only when the task needs Shopify-side filtering, `include_fields`, metafield filtering or delivery, or metaobject events; those webhooks deliver onto `user/...` topics.
* **Prefer GraphQL.** Shopify REST is deprecated in Mechanic. Use the GraphQL Admin API for reading and writing Shopify data.
* **Verify the output format.** A complete Mechanic task is a JSON object with `name`, `script`, `subscriptions`, `subscriptions_template`, `options`, and other fields. If your AI produces only the Liquid code, it's missing the structure needed for import.
* **Watch for async vs sync confusion.** This is the most common AI mistake. `query | shopify` returns data immediately. `{% action "shopify" %}` queues a mutation that runs *after* the task code finishes. If the AI tries to use a mutation result in the same task run, the task will silently fail.
* **Check for preview mode.** Preview each event topic the task subscribes to. Use [preview events and stub data](core/tasks/previews/) to exercise branches that need Shopify data and check the actions the task produces.
* **Webhook orders need `admin_graphql_api_id`.** When an order arrives via webhook (like `shopify/orders/create`), the order ID is REST-style. The task needs to use `order.admin_graphql_api_id` to get the full GraphQL ID for mutations. Using `order.id` directly will fail.
