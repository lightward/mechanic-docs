---
description: Monitor Shopify webhook events, filter by topic or error, and investigate task run results in the Mechanic Events page.
---

# Events

The Events screen shows a live stream of [events](../core/events/) — the triggers that cause your tasks to run. Use it to monitor your automations, and to investigate when a task isn't behaving as expected.

[Debug a Task with Claude Code or Codex](../resources/tutorials/debug-a-task-with-claude-code-or-codex.md) shows how to trace one event, follow a pending callback and find patterns across a week.

## Event list

<figure><img src="../.gitbook/assets/events_mechanic.jpg" alt="The Events list showing recent events with their topics and task run results"><figcaption></figcaption></figure>

Events are displayed in reverse chronological order, showing the time, topic, and task results for each event. The list updates in real time as new events arrive.

### Filtering

Use the **Filters** button to narrow results by search text, date range, error type, event topic, or specific task. The **Errors** tab provides quick access to all events where something went wrong.

Save filter combinations as **custom views** to quickly return to filtered lists you use often.

### Searching your event history

Mechanic keeps your event history ready to search when you use it regularly. After 7 days without search activity at your shop, Mechanic may need time to prepare your history the next time you search, apply a filter, or click **Load more**.

You'll see a message while Mechanic prepares your history, and your results will appear automatically when they're ready. You can also click **Resume updates** to watch new events come in while you wait. Your tasks keep running as usual.

### Storefront form submissions

For a [storefront form](forms.md), open **Submission settings → View events for this webhook topic**. The list can include other forms or integrations that share the same topic. Open an event to inspect its answers and the resulting task and action runs. The form's confirmation means the webhook received the submission; check action results to confirm an email or storage task finished successfully.

## Event detail

<figure><img src="../.gitbook/assets/event_detail_mechanic.jpg" alt="An event detail view showing event runs, task runs, action runs, logs, and event data"><figcaption></figcaption></figure>

Click any event to see exactly what happened: which tasks ran in response, what actions they performed, any errors encountered, and the raw event data (JSON).

When available, choose **Ask why this failed** to [investigate in Mechanic](ask-mechanic.md#investigate-a-failed-event) or **Copy prompt for Claude Code or Codex** to [investigate in your editor](../platform/mechanic-cli.md#investigate-an-event). Check which actions already ran before deciding whether to retry. Investigating or testing a fix won’t retry the event.

If a task failed due to a temporary issue (like a network error), you can **retry** the event to run it again. Use **cancel** to stop a queued event that hasn't started processing yet. You can also **export** the event and all related data as JSON via email — useful for debugging with support or archiving.
