---
description: Ask Mechanic is a built-in AI assistant that answers platform questions, explains features, and helps you find tasks — no setup required.
---

# Ask Mechanic

**Ask Mechanic** uses Claude Sonnet by Anthropic in the Mechanic app. Ask it to find a library Task, explain a Shopify API field, or draft a Task, Form or Function. For example, “When staff update an order’s manufacturing stage, how can we notify the customer only if the stage changed? Show me how to test both cases.”

The assistant on **Learn** answers from public documentation and links to its sources. It has no connection to your shop. Use the app to work with your own automations.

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

**Chat** opens beside your work. On a wide screen, select **Expand Ask Mechanic** for more room. Choose **Terminal** to move the conversation below your work. Drag the handle at the top of Terminal to resize it. Switching views keeps your conversation.

When Shopify Sidekick leaves less room, Terminal moves any context above the conversation. If the app gets too narrow for Terminal, Ask Mechanic temporarily switches to Chat and returns to Terminal when there’s room again.

While Ask Mechanic is answering, use **Stop** or press `Esc` to interrupt it. You can still read any part of the answer that has appeared. Long replies start at your question. Scroll at your own pace or choose **Jump to latest** beside the follow-up input to see the end. Stopping an answer cannot recall what you already sent.

<figure><img src="../.gitbook/assets/ask_mechanic_terminal.jpg" alt="Terminal showing the same question with the shared Function summary on the right"><figcaption></figcaption></figure>

## Find a Task in your shop

Choose **Show my Tasks** in Chat or Terminal, or ask “Can you list my Tasks?” Mechanic shows the Tasks you already have access to. Search by name or trigger, choose **Show more Tasks**, or select a Task’s name to open its editor.

You can browse with **Automation access** off. The list and your search stay in Mechanic. Browsing doesn’t send anything to the assistant.

### Ask about one Task

Anyone with access to these Tasks in Mechanic can share one saved Task in a new chat, even with **Automation access** off. This leaves the shop’s setting unchanged.

1. Choose **Ask** beside a Task. Review its name and the details that will be shared. Choose **Cancel** to go back without sharing anything.
2. Choose **Start new chat**. Mechanic verifies the selection in your shop and shares the Task’s name, enabled status, trigger count, trigger sources, detected action types and the reason for any available library update. The chat starts without code, option values, exact trigger topics, other Tasks, previous messages, attachments or page details.
3. Ask follow-up questions about that snapshot. The assistant can’t refresh it or look up other saved automations in this chat, even if the owner has enabled automatic lookups. To share changes or discuss a different Task, select it from **Show my Tasks** again.

If several Tasks share a name, open the one you want in the editor. If the request fails, **Choose a Task again** takes you back to the list for a new selection and confirmation.

## Review a draft

For a Task, review the subscriptions, options and code. [Preview the Task](../core/tasks/previews/) with an example that should cause an action and one that should do nothing. Check the proposed actions before enabling it.

For a Form, ask for sample answers and expected errors. For a Function, ask for test carts and expected results. When a checked draft is ready and you have access to its builder, choose **Open in builder**. Review the fields or rules and run your own tests there. Opening a draft leaves the decisions to save and publish to you.

## What goes with your question

In an ordinary Chat or Terminal conversation, **Question context** shows the details you can share from the open page. Select **Include with question** and send a question you type. After a successful reply, **Shared in this chat** means you can ask a follow-up without checking the box again. The conversation can use the earlier summary. Mechanic doesn’t automatically send the page again. If you switch pages, change the summary or start a new chat, review the details before including them. Suggested questions don’t attach page details.

* For a Function, you can include its name, type, number of branches and number of test carts. The assistant won’t see the rules or what’s in each cart.
* For a Form, you can include its name, where it appears and how many questions it has.
* For a Task, you can include its name, editor mode, enabled setting and number of preview events.
* On an event page, select **Include with question** to share the displayed topic, such as `shopify/orders/create`, with a question you type. The event ID, payload and runs stay out of the summary. Starting a chat from the Task list leaves out this page topic, even if the box was checked.

The summary can reflect unsaved changes. Sharing it works like typing that information into chat, even with **Automation access** off. With access on, a shared name can also identify a saved automation. Check the name or topic for sensitive details before sharing. Earlier questions can still be part of the conversation.

While Ask Mechanic answers, the panel shows what went with your question. When there are no page details or attachments, the context panel stays hidden. If the selected summary would take your question over 2,048 characters, a note below the input lets you know. Ask Mechanic leaves out the summary and keeps your question intact. Pasted attachments are listed separately and can carry over to follow-ups. Start a new conversation to leave earlier messages and attachments behind.

## Looking up a saved automation by name

Only the shop owner can enable automatic lookups by exact name in **Settings → General → Ask Mechanic → Automation access**. This setting starts off. You can still share a Task from **Show my Tasks**, ask about documentation and write new automations.

With access on, give the exact name of one saved Task, Form or Function. For example, ask “How many required fields does the Form named Custom furniture request have?” If several automations share the name, or Mechanic cannot read it, the assistant cannot give you a reliable answer.

The assistant can see structural details such as field counts or the types of actions a Task contains. These summaries exclude source code, configured values, form submissions, events and runs. A summary cannot confirm whether an automation worked. Review and test any suggested changes before using them.

**What you share in chat** goes to the assistant even when automation access is off. Remove customer details, passwords and API keys from anything you type or paste. Start a new conversation if an older one cannot continue after a change in access or provider.

The owner can turn access off or select **Show access history** in the same settings. Turning it off blocks new automatic lookups by name in Ask Mechanic, the [CLI](../platform/mechanic-cli.md) and [MCP](../platform/mcp.md). It cannot recall information already shared. A connected CLI can still list and pull Tasks using ordinary API token permissions. The MCP summary tool can look up one exact name and cannot list installed Tasks. The assistant on the public documentation site has no connection to your shop.

Read [how Mechanic handles your data](../platform/policies/privacy.md) for details on retention and other AI clients.

## History and limits

**Conversation history** holds up to five recent chats in the current app tab. A reload or a different tab starts fresh. You can reopen a checked Form or Function there while it’s available. Copy anything you want to keep to a safe place before reloading. Mechanic keeps encrypted context for follow-ups for up to one hour per response. If an old chat can’t continue, start a new one.

One answer can require several calls to Claude. The app limits calls per minute and daily usage per shop. Daily and monthly limits are also shared across shops. If you reach a limit, follow the retry guidance or use the docs and task library directly. Daily and monthly usage periods start at midnight UTC. Browsing your Task list in the app does not use a model call.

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
