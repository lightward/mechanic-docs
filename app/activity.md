---
description: Review Mechanic activity over time, spot failures, and drill into event details from the Activity page.
---

# Activity

The Activity page shows event, task, and action runs for your store over time. Use it to spot busy periods, see which tasks and event topics are active, and find failures that need attention.

<figure><img src="../.gitbook/assets/activity_mechanic.jpg" alt="The Activity page showing event, task, action, and failure charts for a Mechanic store"><figcaption></figcaption></figure>

## Check recent failures

On the home page, **Recent activity** shows **Failed runs** when event, task or action runs failed in the last 24 hours. Click **Failed runs** to open Events with error filters for that period. A single event can have several failures. If the original event arrived earlier, widen the date range in Events.

On Home, **Failed in last 24h** appears beside a task when the task or one of its actions failed. Click **View latest failure** to open the event. Check the action results even if the task run succeeded.

For email or Slack alerts, [set up Error reporter](../platform/error-handling.md#email-and-slack-alerts). Opening the task won’t activate alerts.

## Activity overview

Choose a range — 1 hour, 6 hours, 24 hours, 7 days, or 15 days — to review recent Mechanic activity.

At the top of the page, summary cards show totals for events received, event runs, task runs, action runs, and failed runs. The highlights area calls out the most active period, the top event topic or family, and failures that may need attention.

## Charts and filters

Activity charts show events received, task runs, actions, and success or failure patterns. Events can be grouped by topic or family, while task and action charts are grouped by task and action type.

Use chart filters to focus on specific event topics, tasks, action types, or run outcomes. The chart state is reflected in the page URL, so you can share or return to the same Activity view later.

## Drill into events

Click into an Activity chart to open the [Events](events.md) page with filters preselected for that time window. Use Events when you need the exact event, task run, action run, logs, errors, or event data behind a trend.

Use the task links in Activity when you want to open a task directly from its chart.
