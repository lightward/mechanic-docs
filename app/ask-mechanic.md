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

## Asking about a saved automation

The shop owner can turn on **Automation access** in **Settings → General → Ask Mechanic**. It starts off. You can ask about documentation and write new automations with this setting off.

With access on, give the exact name of one saved Task, Form or Function. For example, ask “How many required fields does the Form named Custom furniture request have?” If several automations share the name, or Mechanic cannot read it, the assistant cannot give you a reliable answer.

The assistant can see structural details such as field counts or the types of actions a Task contains. These summaries exclude source code, configured values, form submissions, events and runs. A summary cannot confirm whether an automation worked. Review and test any suggested changes before using them.

**What you share in chat** goes to the assistant even when automation access is off. Ask Mechanic uses Claude by Anthropic as we transition from GitBook. Remove customer details, passwords and API keys from anything you type or paste. Start a new conversation if an older one cannot continue after a change in access or provider.

The owner can turn access off or select **Show access history** in the same settings. Turning it off blocks new summary requests in Ask Mechanic, the [CLI](../platform/mechanic-cli.md) and [MCP](../platform/mcp.md). It cannot recall information already shared. The assistant on the public documentation site has no connection to your shop.

Read [how Mechanic handles your data](../platform/policies/privacy.md) for details on retention and other AI clients.

## For developers

If you're writing tasks in an external AI coding tool (like Claude Code or Cursor), Mechanic also offers tools that connect your editor to the task library and docs. See [Using AI with Mechanic](../ai.md).
