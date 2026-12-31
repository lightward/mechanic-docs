---
description: Connect your Task project through Shopify, test a wholesale order alert with Preview Events, then review or save it disabled.
---

# Build a Task with your own AI

You want one email when a wholesale order reaches $500. A retail order for $800 should send nothing. Build the Task in your editor, prove both cases and stop before it runs on a real order.

If you have a failing Task, [start with the event instead](debug-a-task-with-claude-code-or-codex.md).

## Open your project

**Already using Mechanic?** Update the [CLI](../../platform/mechanic-cli.md#install-the-cli) to 0.4.0 or later. Open your existing project. Leave your files, shop token and CI alone. Skip to [connect through Shopify](#connect-through-shopify).

**First project?** Use a private folder. In a local fish terminal with Node.js 22.20 or newer, install the CLI and add the [Mechanic skills](../../platform/agent-skills.md#install-the-skills) to your chosen tool.

```fish
npm install -g @lightward/mechanic-cli
mechanic --version
npx skills add lightward/mechanic-skills
```

Choose `mechanic-cli` and `mechanic-task-writer`. Open that folder in Claude Code, Codex, Gemini CLI or another coding tool that can run terminal commands. The CLI runs the commands. Skills teach the assistant how to use them. You can do this without MCP.

## Connect through Shopify

If **Build with AI** appears on **Add task**, open it and leave **Use your own AI** selected. Choose **Copy prompt** and paste it into your project. It already includes your shop domain. When the assistant asks what to build, use the [wholesale alert example](#describe-the-rule-and-the-exceptions) below. You can also start manually.

Connected tools must be available for your shop. In an existing project ask the assistant to run `mechanic start --json`. For a new project, replace the example domain in this prompt.

```text
Run mechanic start --shop example.myshopify.com --json. Give me the Shopify approval link and wait for me. Don't pull my Tasks or publish anything.
```

Check the shop, account and request name in Shopify. Personal access includes **private event history and direct Task publishing** for up to 24 hours. Approve only if you trust that tool with both. Tell the assistant “Approved” so it can repeat the command and finish connecting. The CLI keeps separate connections for Claude Code and Codex when it detects them. Other tools, including Gemini CLI, use the terminal connection by default.

Returning tomorrow? The same command reuses working access or gives you a fresh link after expiry. If you only need one event, [use a limited investigation](debug-a-task-with-claude-code-or-codex.md#start-with-one-event).

## Describe the rule and the exceptions

Paste this into the same session. The example uses a fictional address and the tags on the order itself.

```text
Create a new local Mechanic Task called Wholesale order alert. On shopify/orders/create, email ops@example.invalid once if the order has the exact tag wholesale, its currency is USD, its total is at least $500 and it isn't cancelled. Put the order number in the subject.

Save fictional Preview Events with Expected Outcomes for the threshold, one cent under, a retail order, a cancelled order and a CAD order. Run the previews. Show me the proposed recipient and subject and any unexpected actions. Don't save to the shop or send email.
```

Check the [Preview Events](../../core/tasks/previews/events.md#check-what-your-task-would-do) in the local Task. They should make the rule testable the next time someone edits it.

| Order | Expected outcome |
| --- | --- |
| Wholesale, USD 500.00, order #1042 | One email to `ops@example.invalid` with #1042 in the subject |
| Wholesale, USD 499.99 | No actions |
| Retail, USD 800.00 | No actions |
| Cancelled wholesale, USD 650.00 | No actions |
| Wholesale, CAD 800.00 | No actions |

If the retail case proposes an email, ask the assistant to explain which condition let it through, fix the draft and rerun all five cases. A successful preview shows the proposed actions. It sends no email.

## Decide whether to save

You can stop at the local draft. Before saving for real, replace the fictional recipient with a verified address, update the expectations and rerun every preview. Choose one path.

- **Review in Shopify.** Ask “Show me the Shopify review link for this new Task and wait.” Inspect the Liquid, settings and examples. Choose **Save disabled** or **Decline**. Ask the assistant to verify the result and [link the saved Task](../../platform/mechanic-cli.md#review-a-new-task-in-shopify) using the returned ID.
- **Stay in the editor.** Ask for a [dry run](../../platform/mechanic-cli.md#check-the-publish-plan) of just this Task. Check the shop and that it will create one new Task. If you have write access and want to proceed, explicitly ask to publish that one Task.

Both paths create the new Task **disabled**. Check permissions and enable it separately in Mechanic. If the result of a save is unclear, check the Task list before trying again.
