---
description: "Events are triggers that start Mechanic tasks — Shopify webhooks, schedules, or custom sources."
---

# Events

An **event** represents something that happened — a new order, a product update, midnight rolling around, or a webhook arriving from an external service. Events are the entry point to all Mechanic automation: when an event occurs, Mechanic checks which tasks are subscribed to it and runs them. Tasks can also emit new events, making it possible to build multi-step workflows where one task's output drives another.

An event always has a [**topic**](topics.md) and **data** (even if the data is null/nil). Event attributes may be referenced in Liquid using the [**Event object**](../../platform/liquid/objects/event.md).

## Where events come from

Events reach Mechanic from several sources:

* **[ShopifyQL events](../../platform/events/shopifyql.md)** — Trigger tasks with Shopify Analytics, for example when today’s sales reach $5,000. Use [Add subscription](../tasks/subscriptions.md#add-a-subscription) to pick an existing event or create one.
* **Shopify webhooks** — Shopify sends events when something changes in your store. For example, `shopify/orders/create` fires when a new order is placed, and `shopify/products/update` fires when a product is edited. These are the most common event source.
* **Schedules** — Mechanic can generate events on a schedule. A topic like [`mechanic/scheduler/daily`](../../platform/events/topics.md#scheduler) fires once per day, useful for reporting, cleanup, or monitoring tasks.
* **On-demand runs** — Tasks can be run manually using `mechanic/user` topics. Topics like `mechanic/user/trigger`, `mechanic/user/text`, and `mechanic/user/form` add a "Run task" button in the Mechanic app. Topics like `mechanic/user/order` respond to [Shopify admin action links](../shopify/admin-action-links.md).
* **Custom events** — Developers can define their own event topics in the `user/` domain (e.g. `user/orders/export`). Tasks can generate them with the [Event action](../actions/event.md), which is useful for chaining tasks together in multi-step workflows. [Mechanic webhooks](../../platform/webhooks.md) can generate them from external HTTP requests, and [custom Shopify webhooks](../../platform/shopify/custom-webhooks.md) can generate them from filtered or customized Shopify webhook deliveries.

Each event carries **data** that tasks can use. For a Shopify webhook event, this is the resource data sent by Shopify (e.g. the order object). For scheduled events, the data is minimal. Tasks access this data through the [Event object](../../platform/liquid/objects/event.md) in Liquid.

For a complete reference of available event topics, see the [Event topic list](../../platform/events/topics.md).

## What happens next

When an event arrives, Mechanic creates a [**run**](../runs/) to process it. Each run evaluates every [task](../tasks/) that subscribes to that event's topic. If a task generates [actions](../actions/) (like a Shopify API call or an email), those actions are queued and performed after the task run completes.

This is the core execution flow: **Event** → **Task Run** → **Action Run(s)**. To learn more, see [Runs](../runs/).

{% hint style="info" %}
Incoming events may be selectively skipped using [event filters](../../platform/events/filters.md). For handling high-frequency events, see [Debouncing events](../../techniques/debouncing-events.md).
{% endhint %}
