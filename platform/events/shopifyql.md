---
description: Trigger Mechanic tasks with Shopify Analytics. Set a daily sales goal, choose when it can trigger again, and share it across tasks.
---

# ShopifyQL events

Use ShopifyQL events to trigger tasks with Shopify Analytics. For example, when today’s sales reach $5,000, one task could email your team and another could end a promotion. Both can subscribe to the same event.

Choose a metric, like total sales, and set a condition. Mechanic runs your ShopifyQL query and checks the value it returns. It normally checks every 10 minutes while at least one subscribed task is enabled. **A check by itself doesn't run your task.** With a daily goal, if you reach it at lunchtime, checks for that event pause automatically until tomorrow.

## Try a daily sales goal

Start with a task that only logs the result. You can add an action once you've seen a real reading.

1. Open the task's code editor. Choose **Add subscription** → **ShopifyQL events** → **New**.
2. Name the event **Daily sales goal reached**. Give it an unused topic, such as `user/sales/daily_goal`.
3. For **ShopifyQL query**, enter `FROM sales SHOW total_sales DURING today`. Your query should return a single row with a numeric column.
4. Set **Metric** to `total_sales`, **Condition** to **Reaches or exceeds**, and **Threshold** to `5000`. Enter the number without a currency symbol or thousands separator.
5. Choose **Once per period** and **Day**. Leave **Set an end time** unchecked to repeat every day. Click **Add to task**.

![New ShopifyQL event in the task editor with a 5,000 daily sales goal and Once per period selected](../../.gitbook/assets/shopifyql-triggers-editor.jpg)

For this example, keep only `user/sales/daily_goal` in **Subscriptions**. Use this code to log the value that triggered the event.

```liquid
{% log event.data.value %}
```

Save the task, enable it, and approve access to reports if prompted. Shopify requires the [`read_reports` permission](https://shopify.dev/docs/api/admin-graphql/latest/queries/shopifyqlQuery) to run ShopifyQL queries. Saving creates the event in **Settings**. Previewing or discarding the draft leaves the shop unchanged.

If a check returns 4,900 and the next one returns 5,084.35, the task logs `5084.35`. Checks for this event pause for the rest of the day. They resume at the first scheduled check after midnight in the shop's time zone. That day's first reading can trigger the task even if it's already over 5,000.

## Choose when to send the event

| Choice | What happens |
| --- | --- |
| **Once** | The first successful reading sets a starting value. Send one event when the condition changes from false to true, then stop. An end time is required. |
| **Once per period** | Send on the first matching reading, then pause until the next day, week or month. Weeks start on Monday. Months start on the first. |
| **Every time the condition becomes true** | The first successful reading sets a starting value. Send each time the condition changes from false to true. Another event requires a reading that no longer matches, followed by one that does. |

For example, if sales are already above your goal when you enable the task, **Once per period** can send an event on the first check. **Once** and **Every time the condition becomes true** wait for a new crossing.

The query controls what you measure. The period controls when another event can be sent. Use `DURING today` for today's sales. For a weekly total, use `DURING this_week` and choose **Week**. Recurring events can run indefinitely. If you set an end time, choose one within the next 30 days. The editor shows end times in your browser's time zone.

{% hint style="warning" %}
It can take time for new orders to appear in Shopify Analytics. Mechanic can also miss a brief change between checks. Allow for extra sales if a task ends a promotion. A daily reset only resumes checks. If you want a discount to start again tomorrow, arrange that separately.
{% endhint %}

## Share an event between tasks

In a second task, choose **Add subscription** → **ShopifyQL events** and select the existing event by name. You can also type its topic directly into **Subscriptions**. Typing a topic alone doesn't set up the query.

![ShopifyQL events available to a task, with the daily goal already shared by two tasks](../../.gitbook/assets/subscription-dropdown-shopifyql.jpg)

Open **Settings** → **ShopifyQL events** to check the last reading, see when checks resume, or review subscribed tasks. Editing a shared event affects all of them. Changing the query or condition resets its starting value. Disable the last active subscriber to pause checks. Remove all subscriptions before deleting an event.

A shop can check up to 10 distinct queries in a 10-minute interval. If more are waiting, Mechanic prioritizes the least recently checked. Tasks sharing the same event share its checks.

## Install a task from the library

When a task includes a ShopifyQL event, choose a compatible event already in your shop or create a new one. Review the threshold and end time before reusing an event. The existing settings stay in place.

If the suggested topic is already in use by an event with a different query, the editor offers an unused name such as `user/sales/daily_goal_2`. Accept it and review the preview. Mechanic updates the subscription and supported topic comparisons in the task code. Compatible library updates keep your choice. The original event and its tasks stay as they were.

## Use the result in Liquid

The event's topic is available as `event.topic`. Read the result from `event.data`.

| Field | Meaning |
| --- | --- |
| `value` | The reading that triggered this event |
| `previous_value` | The previous successful reading, or `nil` if there wasn't one |
| `metric`, `operator`, `threshold` | The column, comparison and target that were checked |
| `name`, `checked_at` | The event name and the time of the check |

Readings and thresholds are decimal strings. To use a value in Liquid arithmetic, convert it with `event.data.value | times: 1.0`. If a task needs multiple rows from a query, see [Query analytics data with ShopifyQL](../../resources/tutorials/query-analytics-data-with-shopifyql.md).

If a check fails, look in **Settings** → **ShopifyQL events**. Check that the task is enabled, Shopify has granted `read_reports`, and the query returns exactly one row with the metric you named. Correct an invalid query to resume checks. Temporary errors can delay the next check.
