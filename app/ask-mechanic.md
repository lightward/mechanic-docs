---
description: Ask Mechanic is a built-in AI assistant that answers platform questions, explains features, and helps you find tasks — no setup required.
---

# Ask Mechanic

**Ask Mechanic** is Mechanic's built-in AI assistant. It can answer platform questions, help you find tasks, and explain how features work — all without leaving the app. It has access to Mechanic's full documentation and Shopify's API documentation.

Look for the **Ask Mechanic** button in the Mechanic app to get started, or press `Cmd/Ctrl + J` to toggle it from anywhere (see [Keyboard shortcuts](keyboard-shortcuts.md)). No setup or external tools needed.

<figure><img src="../.gitbook/assets/ask_mechanic.jpg" alt="The Ask Mechanic panel open inside the Mechanic app"><figcaption></figcaption></figure>

{% hint style="warning" %}
Mechanic support covers the platform and tasks from the [task library](../resources/task-library/). Custom tasks (including AI-generated tasks) are not covered by support — for help with custom task logic, ask in the [Mechanic Slack community](../resources/slack.md) or [hire a developer](../hire-a-developer.md).
{% endhint %}

## What you can ask

* "How do I subscribe to Shopify order creation events?"
* "What action types are available?"
* "How do I respond to action results?"
* "What integrations does Mechanic support?"
* "Find a task that auto-tags orders by discount code"

Ask Mechanic can also expand for more room or dock to the bottom of the app in a terminal-style view:

<figure><img src="../.gitbook/assets/ask_mechanic_terminal.jpg" alt="Ask Mechanic docked to the bottom of the Mechanic app"><figcaption></figcaption></figure>

## For developers

If you're writing tasks in an external AI coding tool (like Claude Code or Cursor), Mechanic also offers tools that connect your editor to the task library and docs. See [Using AI with Mechanic](../ai.md).

## Review an automation on staging

This pilot is available on selected staging shops. Use synthetic examples. When the Claude pilot is enabled, Anthropic receives your questions, pasted text, conversation and selected tool results. Keep credentials, private records and personal data out of test conversations.

- For a **Task**, choose **Review task** or paste a task into **Preview and test a task**. Check [the expected actions](../core/tasks/previews/events.md#check-what-your-task-would-do), proposed changes and permissions. Confirm **Save disabled** when you're ready. The review expires after 15 minutes.
- For a **Form**, choose **Open in builder**. Check what appears, which answers are required and what will be submitted. Select the destination and shop resources as needed. Choose **Save** to keep an unpublished draft. Keep your example answers separately.
- For a **Function**, choose **Open in builder**, inspect the saved test carts and verify the intended checkout rule. Choose **Save draft**. A match on an imported example still needs testing with this shop's configuration.

Opening the builder leaves the draft unsaved. Check the shop and the exact changes before saving. Publishing or enabling is a separate decision. To test the same files from a terminal, see [staging review commands](../platform/mechanic-cli.md#review-a-task-on-staging).

## Review a live change on staging

A staging shop can still have real customers. On an eligible shop, choose **Review a live change** in Ask Mechanic. Select the saved item or enter its UUID. After saving a disabled Task, you can also choose **Review before enabling**. Save Forms and Functions in their builders first.

Choose **Review change** and check the shop, version, saved definition and warnings. Ask shows this review outside the conversation. You can cancel here. To proceed, acknowledge the effects and confirm the specific change yourself within five minutes.

* **Enable a Task** to respond to matching events. Check the triggers, permissions, recipients and potential changes to shop data. Disabling stops future triggers. Queued work may finish and emails cannot be recalled.
* **Publish a Form** to make it available on its configured surface. Check placement, who can submit it and where answers go. Unpublishing leaves earlier submissions and actions intact.
* **Activate a Function** to change cart or checkout behaviour. Check products, conditions and the effect on customers. Deactivating leaves completed orders unchanged.

To reverse a change, start another review. Check the live version even if you have newer unsaved or unpublished edits. If a change is pending or interrupted, check its status in Mechanic before doing anything else. For a Function, inspect Shopify publication history. Avoid repeating the request.

[CLI review commands](../platform/mechanic-cli.md#confirm-a-live-change-on-staging) and MCP use the same approval process. The MCP client must support a trusted confirmation form. If yours cannot show one, open Ask Mechanic for a fresh review.
