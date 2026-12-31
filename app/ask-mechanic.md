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

## Find and set up a library task

Describe the result you want in your own words, like “Mark orders from first-time shoppers.” If a library search returns no matches, choose **Ask Mechanic to find a match**. Review the suggested question, which includes your search, then send it when you’re ready.

Choose **Ask Mechanic about setup** in **Configure** for help with the options and preview. The question can include the public library task’s name. It doesn’t copy your settings or code. If you already have an unfinished question, you’ll keep it.

After saving, open **How to check a run**. Choose **View task events** to see what happened, or **Ask Mechanic for help** to learn how to read the results. [Walk through a first order tagging example](task-editor.md#set-up-your-first-task-without-code).

## Build a task

Choose **Build with AI** on **Add task** or beside **Code** in the [task editor](task-editor.md#build-with-ai) when available. Choose **Ask Mechanic**, edit your prompt and select **Send to Ask Mechanic**. This starts a new chat. To work in your own editor, leave **Use your own AI** selected and choose **Copy prompt**.

## Did my task do what I expected?

Open **View task events** on a saved task, then open the event. Choose **Ask Mechanic what happened** if investigations are available. Edit the question before starting. On an order creation or update, try **Did this order get tagged?**

* **Start with the summary** to see which tasks ran and whether their actions completed, failed or are still pending. A green task run can have no actions.
* **Share stored action results** for the relevant task to check Shopify’s reply. For a direct tag request, Mechanic checks whether the target was this order. If Shopify accepted it, open the order in Shopify to see which tags are there now. The response alone can’t tell you whether the tag was already there or was removed later.
* **Include Task logs and errors** to find out why a task skipped an action or failed. For example, the first-order tagging task logs the customer’s order count for a repeat purchase. A count of two explains why the second order was skipped. If the task didn’t log a reason, Ask may only be able to tell you that it took no action.

Choose the task before sharing private results or logs. You can leave task code, live reads and recorded event data off. Review the question and access, then choose **Start investigation**.

## Investigate a failed event

When investigations are available, open the event and choose **Ask why this failed** or **Ask Mechanic what happened**. You can also choose **Investigate Task runs** in Ask Mechanic.

1. Check the shop and event. Start with run summaries. Select **Include Task logs and errors** only if you need the details. Choose the affected Task before sharing its code.
2. On an event, choose **More options for following events and testing changes**. For recent task runs, choose **Show options for action results and draft tests**. Select **Test with recorded event data** to compare a proposed script with the original. Choose **Follow new events in this workflow** only if you need to watch the next steps as they happen.
3. Choose **Start investigation**. Ask “Which step failed, what already ran, and what’s still pending?” When following a workflow, choose **Explain latest changes** to ask about new activity. If a fix is needed, ask for a before and after comparison with the same input.
4. To change the existing Task, choose **Review changes**. Check the Task name, enabled state and exact script diff. **Apply changes** saves that version. Decline to leave it alone. A changed Task needs a new review.
5. Choose **End investigation** when you’re done. A session lasts up to 30 minutes. Check the expiry shown in the panel.

An investigation can share event identifiers, topics, Task names, run details and sample data with Claude by Anthropic. Logs, code and test results can contain private shop or customer information. Check the selected access even when **Automation access** is off. Ending access cannot recall material already shared.

### Test without a failed event

Choose **Test a Task draft** and review **Allow draft tests with live Shopify reads** before choosing **Start draft test**. A draft can query current shop data. Only allow this for code you trust. A preview doesn’t run the proposed actions, save the Task or prove Shopify would accept a write. This test doesn’t require access to event history.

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
