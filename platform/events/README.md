---
description: >-
  Mechanic event sources, topics, and filters — Shopify webhooks, scheduled events, custom triggers, and more.
---

# Events

In Mechanic, an [event](../../core/events/) represents something that happened — a new order, a scheduled timer firing, an incoming email, or a custom trigger. Events are the starting point for all automation: every task run begins with an event.

## How events work

Each event has a **topic** (like `shopify/orders/create`) and **data** (the payload from Shopify or another source). [Tasks](../../core/tasks/) declare interest in events by adding [subscriptions](../../core/tasks/subscriptions.md) that match specific topics. When an event arrives, Mechanic checks each enabled task’s subscriptions. A subscription can also specify which fields must change to trigger a run.

## Event sources

Events can come from several places:

* **[Shopify field watches](shopify-field-watches.md)** — run when a selected field changes, such as a variant’s price (preview)
* **Shopify webhooks** — triggered by activity in your store (orders, customers, products, fulfillments, etc.)
* **Mechanic scheduler** — timed events like `mechanic/scheduler/daily` or `mechanic/scheduler/hourly`
* **[ShopifyQL events](shopifyql.md)** — trigger tasks with Shopify Analytics, for example when you reach a daily sales goal
* **On-demand runs** — tasks run manually via the Mechanic app (`mechanic/user/trigger`, `mechanic/user/text`, `mechanic/user/form`) or via [Shopify admin action links](../../core/shopify/admin-action-links.md) (`mechanic/user/order`, etc.)
* **Custom events** — events fired by tasks using the [Event action](../../core/actions/event.md), enabling multi-step workflows
* **Incoming email** — emails sent to your store's Mechanic address trigger `mechanic/emails/received`
* **Error events** — `mechanic/errors/task`, `mechanic/errors/action`, and `mechanic/errors/event` fire when something goes wrong

## In this section

* [Event topic list](topics.md) — a complete index of all available event topics
* [Shopify topics](topics.md#shopify) — native Shopify webhook topics that tasks can subscribe to directly
* [Event filters](filters.md) — selectively skip events before they reach your tasks
