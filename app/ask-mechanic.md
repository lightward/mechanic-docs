---
description: Ask Mechanic is a built-in AI assistant that answers platform questions, explains features, and helps you find tasks — no setup required.
---

# Ask Mechanic

**Ask Mechanic** is Mechanic's built-in AI assistant. It can answer platform questions, help you find tasks, and explain how features work — all without leaving the app. It has access to Mechanic's full documentation and Shopify's API documentation.

Look for the **Ask Mechanic** button in the Mechanic app to get started, or press `Cmd/Ctrl + J` to toggle it from anywhere (see [Keyboard shortcuts](keyboard-shortcuts.md)). No setup or external tools needed.

<figure><img src="../.gitbook/assets/ask_mechanic.jpg" alt="Chat showing the Function summary shared with a question and a Stop button"><figcaption></figcaption></figure>

{% hint style="warning" %}
Mechanic support covers the platform and tasks from the [task library](../resources/task-library/). Custom tasks (including AI-generated tasks) are not covered by support — for help with custom task logic, ask in the [Mechanic Slack community](../resources/slack.md) or [hire a developer](../hire-a-developer.md).
{% endhint %}

## What you can ask

* "How do I subscribe to Shopify order creation events?"
* "What action types are available?"
* "How do I respond to action results?"
* "What integrations does Mechanic support?"
* "Find a task that auto-tags orders by discount code"

## Expand or dock Ask Mechanic

**Chat** opens beside your work. On a wide screen, select **Expand Ask Mechanic** for more room, or choose **Terminal** to move the conversation below your work. Drag the handle at the top of Terminal to resize it. Choose **Chat** to return to the side. Switching views keeps your conversation.

While Ask Mechanic is answering, use **Stop** or press `Esc` to interrupt it. You can still read any part of the answer that has appeared. Type a follow-up at the bottom of the conversation.

<figure><img src="../.gitbook/assets/ask_mechanic_terminal.jpg" alt="Terminal showing the same question with the shared Function summary on the right"><figcaption></figcaption></figure>

## What goes with your question

In both Chat and Terminal, **Question context** shows the details you can share from the open page. Select **Include with question** and send a question from the input to share those details once. Suggested questions don’t include page details. Opening Ask Mechanic leaves the box unchecked. Review the details again if you switch pages or edit the summary.

* For a Function, you can include its name, type, number of branches and number of test carts. The assistant won’t see the rules or what’s in each cart.
* For a Form, you can include its name, where it appears and how many questions it has.
* For a Task, you can include its name, editor mode, enabled setting and number of preview events.
* For an event, you can share the displayed topic, such as `shopify/orders/create`. The event ID, payload and runs stay out of the summary.

The summary can reflect unsaved changes. Sharing it works like typing that information into chat, even with **Automation access** off. With access on, a shared name can also identify a saved automation. Check the name or topic for sensitive details before sharing. Earlier questions can still be part of the conversation.

While Ask Mechanic answers, the panel shows what went with your question. When there are no page details or attachments, the context panel stays hidden. If the selected summary would make your question too long, a note below the input lets you know. Ask Mechanic leaves out the summary and keeps your question intact. Pasted attachments are listed separately and can carry over to follow-ups. Start a new conversation to leave earlier messages and attachments behind.

## Asking about a saved automation

The shop owner can turn on **Automation access** in **Settings → General → Ask Mechanic**. It starts off. You can ask about documentation and write new automations with this setting off.

With access on, give the exact name of one saved Task, Form or Function. For example, ask “How many required fields does the Form named Custom furniture request have?” If several automations share the name, or Mechanic cannot read it, the assistant cannot give you a reliable answer.

The assistant can see structural details such as field counts or the types of actions a Task contains. These summaries exclude source code, configured values, form submissions, events and runs. A summary cannot confirm whether an automation worked. Review and test any suggested changes before using them.

**What you share in chat** goes to the assistant even when automation access is off. Ask Mechanic uses Claude by Anthropic as we transition from GitBook. Remove customer details, passwords and API keys from anything you type or paste. Start a new conversation if an older one cannot continue after a change in access or provider.

The owner can turn access off or select **Show access history** in the same settings. Turning it off blocks new summary requests in Ask Mechanic, the [CLI](../platform/mechanic-cli.md) and [MCP](../platform/mcp.md). It cannot recall information already shared. The assistant on the public documentation site has no connection to your shop.

Read [how Mechanic handles your data](../platform/policies/privacy.md) for details on retention and other AI clients.

## For developers

If you're writing tasks in an external AI coding tool (like Claude Code or Cursor), Mechanic also offers tools that connect your editor to the task library and docs. See [Using AI with Mechanic](../ai.md).
