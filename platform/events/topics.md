---
description: A complete index
---

# Event topic list

Mechanic supports a variety of [**event topics**](../../core/events/topics.md), each a classification of an [**event**](../../core/events/). Each [**task**](../../core/tasks/) can signal its interest in specific topics by using [**subscriptions**](../../core/tasks/subscriptions.md).

This page lists built-in topics by domain. You can also subscribe to topics that belong to your shop.

In the task editor, open **Advanced mode** → **Code** → [**Add subscription**](../../core/tasks/subscriptions.md#add-a-subscription). Search by name or topic, or type a topic directly into **Subscriptions**.

* [ShopifyQL events](shopifyql.md) trigger tasks with Shopify Analytics. For example, run a task when today’s sales reach $5,000. See [an example topic](#shopifyql-events).
* [Mechanic webhooks](../webhooks.md) and [custom Shopify webhooks](../shopify/custom-webhooks.md) use topics you choose for your shop.

Looking for Shopify webhook topics? Jump straight to the [Shopify topic list](#shopify).

{% hint style="info" %}
Incoming events may be selectively filtered out using [event filters](filters.md).
{% endhint %}

## Mechanic

### Actions

* **mechanic/actions/perform**\
  Occurs when an action has been performed, regardless of its success or failure. A task may subscribe to this topic to be notified when each of its actions have been performed, so that the task may then respond to the results. To skip emitting this follow-up for a specific action, set `__perform_event: false` on that action.

### Emails

* **mechanic/emails/received**\
  Occurs when Mechanic receives an email sent to the store's dedicated email address. (A store at example.myshopify.com can receive email at example@mail.usemechanic.com.)

### Errors

{% hint style="info" %}
Learn more about [error handling](../error-handling.md).
{% endhint %}

*   **mechanic/errors/action**

    Occurs when an action fails.
* **mechanic/errors/event**\
  Occurs when an event run fails.
* **mechanic/errors/task**\
  Occurs when a task run fails.

### Scheduler

* **mechanic/scheduler/10min**\
  Runs every 10 minutes.
* **mechanic/scheduler/15min**\
  Runs every 15 minutes.
* **mechanic/scheduler/20min**\
  Runs every 20 minutes. (You see where this is going.)
* **mechanic/scheduler/30min**\
  Runs every 30 minutes.
* **mechanic/scheduler/hourly**\
  Runs every hour, on the hour.
* **mechanic/scheduler/daily**\
  Runs at midnight, in the store's local timezone.
* **mechanic/scheduler/monday**\
  Runs every Monday at midnight, in the store's local timezone. (Note: this would be at the end of Sunday evening). Each named weekday is supported.
* **mechanic/scheduler/monthly**\
  Runs at midnight on the 1st of the month, in the store's local timezone.

{% hint style="info" %}
More specific times can be achieved by subscribing to an event topic with a delay (e.g. "mechanic/scheduler/daily+5.hours"). There is no limit to the length of the delay, including delaying longer than the scheduler interval itself (e.g. "mechanic/scheduler/daily+100.hours"). To learn more, see [Subscriptions](../../core/tasks/subscriptions.md).
{% endhint %}

### User

Not to be confused with the [User event domain](#user) (for custom, developer-defined events like `user/foo/bar`), `mechanic/user` topics are for tasks that are run on demand — either from a button in the Mechanic app, or via [Shopify admin action links](../../core/shopify/admin-action-links.md). [Run links](../integrations/run-links.md) are available for these topics.

* **mechanic/user/trigger**\
  When used, adds a "Run task" button to the task itself. This button generates a new event, to which only this task will respond.
* **mechanic/user/text**\
  When used, adds a "Run task" button to the task itself. This button prompts the user with a multi-line text box. When submitted, an event is generated, to which only this task will respond. The event contains the user's input in its data, making user's input available in `event.data`.
* **mechanic/user/form**\
  When used, adds a "Run task" button to the task itself. When Run Task button is clicked they are presented with form that contains any [task options](../../core/tasks/options/) that have the `_userform` flag. When submitted, an event is generated, to which only this task will respond. See [User Form](../../core/tasks/user-form.md) for details. The user's input is available in Liquid as `input.<name>`.

The following mechanic/user topics are typically used with [Shopify admin action links](../../core/shopify/admin-action-links.md), and are documented there more fully.

* **mechanic/user/collection**\
  Occurs when a user sends a collection to Mechanic
* **mechanic/user/customer**\
  **mechanic/user/customers**\
  Occurs when a user sends one or more customers to Mechanic
* **mechanic/user/draft\_order**\
  **mechanic/user/draft\_orders**\
  Occurs when a user sends one or more draft orders to Mechanic
* **mechanic/user/order**\
  **mechanic/user/orders**\
  Occurs when a user sends one or more orders to Mechanic
* **mechanic/user/variant**\
  **mechanic/user/variants**\
  Occurs when a user sends one or more product variants to Mechanic
* **mechanic/user/product**\
  **mechanic/user/products**\
  Occurs when a user sends one or more products to Mechanic

<a id="shopify"></a>

## Shopify

These are the native `shopify/...` topics that tasks can subscribe to directly. They are generated by Shopify webhooks, and are the right default for most Shopify-triggered tasks.

For a description of when each topic fires, see [Shopify's webhook documentation](https://shopify.dev/docs/api/webhooks).

Need metaobject events, metafield filters, customized payloads, or custom routing? See [Advanced Shopify topic notes](#advanced-shopify-topic-notes).

* shopify/batch/action\_completed
* shopify/batch/action\_created
* shopify/batch/closed
* shopify/batch/created
* shopify/batch/deleted
* shopify/batch/item\_added
* shopify/batch/item\_moved
* shopify/batch/item\_removed
* shopify/batch/item\_transferred
* shopify/batch/item\_unverified
* shopify/batch/item\_verified
* shopify/batch/renamed
* shopify/batch/reopened
* shopify/batch/step\_assigned
* shopify/batch/step\_unassigned
* shopify/batch\_workflow/created
* shopify/batch\_workflow/version\_published
* shopify/carts/create
* shopify/carts/update
* shopify/channels/delete
* shopify/checkout\_and\_accounts\_configurations/update
* shopify/checkouts/create
* shopify/checkouts/delete
* shopify/checkouts/update
* shopify/collections/create
* shopify/collections/delete
* shopify/collections/update
* shopify/companies/create
* shopify/companies/delete
* shopify/companies/update
* shopify/company\_contact\_roles/assign
* shopify/company\_contact\_roles/revoke
* shopify/company\_contacts/create
* shopify/company\_contacts/delete
* shopify/company\_contacts/update
* shopify/company\_locations/create
* shopify/company\_locations/delete
* shopify/company\_locations/update
* shopify/customer/joined\_segment
* shopify/customer/left\_segment
* shopify/customer/tags\_added
* shopify/customer/tags\_removed
* shopify/customer\_account\_settings/update
* shopify/customer\_groups/create
* shopify/customer\_groups/delete
* shopify/customer\_groups/update
* shopify/customers/create
* shopify/customers/delete
* shopify/customers/disable
* shopify/customers/enable
* shopify/customers/merge
* shopify/customers/purchasing\_summary
* shopify/customers/update
* shopify/customers\_email\_marketing\_consent/update
* shopify/customers\_marketing\_consent/update
* shopify/customers\_whats\_app\_marketing\_consent/update
* shopify/delivery\_promise\_settings/update
* shopify/discounts/create
* shopify/discounts/delete
* shopify/discounts/redeemcode\_added
* shopify/discounts/redeemcode\_removed
* shopify/discounts/update
* shopify/disputes/create
* shopify/disputes/update
* shopify/domains/create
* shopify/domains/destroy
* shopify/domains/update
* shopify/draft\_orders/create
* shopify/draft\_orders/delete
* shopify/draft\_orders/update
* shopify/finance\_app\_staff\_member/delete
* shopify/finance\_app\_staff\_member/grant
* shopify/finance\_app\_staff\_member/revoke
* shopify/finance\_app\_staff\_member/update
* shopify/finance\_kyc\_information/update
* shopify/fulfillment\_events/create
* shopify/fulfillment\_events/delete
* shopify/fulfillment\_holds/added
* shopify/fulfillment\_holds/released
* shopify/fulfillment\_orders/cancellation\_request\_accepted
* shopify/fulfillment\_orders/cancellation\_request\_rejected
* shopify/fulfillment\_orders/cancellation\_request\_submitted
* shopify/fulfillment\_orders/cancelled
* shopify/fulfillment\_orders/fulfillment\_request\_accepted
* shopify/fulfillment\_orders/fulfillment\_request\_rejected
* shopify/fulfillment\_orders/fulfillment\_request\_submitted
* shopify/fulfillment\_orders/fulfillment\_service\_failed\_to\_complete
* shopify/fulfillment\_orders/hold\_released
* shopify/fulfillment\_orders/line\_items\_prepared\_for\_local\_delivery
* shopify/fulfillment\_orders/line\_items\_prepared\_for\_pickup
* shopify/fulfillment\_orders/manually\_reported\_progress\_stopped
* shopify/fulfillment\_orders/merged
* shopify/fulfillment\_orders/moved
* shopify/fulfillment\_orders/order\_routing\_complete
* shopify/fulfillment\_orders/placed\_on\_hold
* shopify/fulfillment\_orders/progress\_reported
* shopify/fulfillment\_orders/rescheduled
* shopify/fulfillment\_orders/scheduled\_fulfillment\_order\_ready
* shopify/fulfillment\_orders/split
* shopify/fulfillments/create
* shopify/fulfillments/update
* shopify/inventory\_counts/canceled
* shopify/inventory\_counts/completed
* shopify/inventory\_counts/created
* shopify/inventory\_counts/line\_added
* shopify/inventory\_counts/line\_removed
* shopify/inventory\_counts/updated
* shopify/inventory\_items/create
* shopify/inventory\_items/delete
* shopify/inventory\_items/update
* shopify/inventory\_levels/connect
* shopify/inventory\_levels/disconnect
* shopify/inventory\_levels/update
* shopify/inventory\_shipments/add\_items
* shopify/inventory\_shipments/create
* shopify/inventory\_shipments/delete
* shopify/inventory\_shipments/mark\_in\_transit
* shopify/inventory\_shipments/receive\_items
* shopify/inventory\_shipments/remove\_items
* shopify/inventory\_shipments/update\_item\_quantities
* shopify/inventory\_shipments/update\_tracking
* shopify/inventory\_transfers/add\_items
* shopify/inventory\_transfers/cancel
* shopify/inventory\_transfers/complete
* shopify/inventory\_transfers/ready\_to\_ship
* shopify/inventory\_transfers/remove\_items
* shopify/inventory\_transfers/update\_item\_quantities
* shopify/inventory\_transfers/updated
* shopify/locales/create
* shopify/locales/destroy
* shopify/locales/update
* shopify/locations/activate
* shopify/locations/create
* shopify/locations/deactivate
* shopify/locations/delete
* shopify/locations/update
* shopify/machine\_translation\_batch/completed
* shopify/markets/create
* shopify/markets/delete
* shopify/markets/update
* shopify/markets\_backup\_region/update
* shopify/metafield\_definitions/create
* shopify/metafield\_definitions/delete
* shopify/metafield\_definitions/update
* shopify/order\_transactions/create
* shopify/orders/cancelled
* shopify/orders/create
* shopify/orders/delete
* shopify/orders/edited
* shopify/orders/fulfilled
* shopify/orders/link\_requested
* shopify/orders/paid
* shopify/orders/partially\_fulfilled
* shopify/orders/risk\_assessment\_changed
* shopify/orders/shopify\_protect\_eligibility\_changed
* shopify/orders/updated
* shopify/payment\_schedules/due
* shopify/payment\_terms/create
* shopify/payment\_terms/delete
* shopify/payment\_terms/update
* shopify/product\_feeds/create
* shopify/product\_feeds/full\_sync
* shopify/product\_feeds/full\_sync\_finish
* shopify/product\_feeds/incremental\_sync
* shopify/product\_feeds/update
* shopify/products/create
* shopify/products/delete
* shopify/products/update
* shopify/profiles/create
* shopify/profiles/delete
* shopify/profiles/update
* shopify/publications/delete
* shopify/refunds/create
* shopify/requested\_order\_edit/created
* shopify/requested\_order\_edit/declined
* shopify/requested\_order\_edit/resolved
* shopify/returns/approve
* shopify/returns/cancel
* shopify/returns/close
* shopify/returns/decline
* shopify/returns/process
* shopify/returns/reopen
* shopify/returns/request
* shopify/returns/update
* shopify/reverse\_deliveries/attach\_deliverable
* shopify/reverse\_fulfillment\_orders/dispose
* shopify/rollouts/create
* shopify/rollouts/delete
* shopify/rollouts/resource\_change\_added
* shopify/rollouts/resource\_change\_removed
* shopify/rollouts/resource\_change\_updated
* shopify/rollouts/update
* shopify/segments/create
* shopify/segments/delete
* shopify/segments/update
* shopify/shop/update
* shopify/tax\_partners/update
* shopify/tax\_summaries/create
* shopify/tender\_transactions/create
* shopify/themes/create
* shopify/themes/delete
* shopify/themes/publish
* shopify/themes/update
* shopify/variants/in\_stock
* shopify/variants/out\_of\_stock

<a id="advanced-shopify-topic-notes"></a>

### Advanced Shopify topic notes

Need filtered deliveries, slimmer payloads, metafield filtering or delivery, or one-to-one routing to a `user/...` topic? Use [custom Shopify webhooks](../shopify/custom-webhooks.md).

Metaobject webhook topics are not part of Mechanic's native `shopify/...` subscription list. To receive `shopify/metaobjects/create`, `shopify/metaobjects/update`, or `shopify/metaobjects/delete`, use [custom Shopify webhooks](../shopify/custom-webhooks.md#how-do-i-receive-shopify-metaobject-webhooks-in-mechanic) with Shopify's required `type:` filter. For a task-focused walkthrough, see [Subscribe to Shopify metaobject events](../../techniques/subscribe-to-shopify-metaobject-events.md).

{% hint style="warning" %}
Mechanic does not support Shopify event topics that are scoped to an individual app. For example, Shopify only sends product\_listings/add events to the app responsible for the relevant sales channel, and only sends subscription\_contracts/create events to the app responsible for the relevant customer subscriptions. This scoping renders topics like these irrelevant for apps like Mechanic.
{% endhint %}

## User

The User event domain is for custom, user-generated events, having any subject and verb (e.g. "user/foo/bar"). As with all events, a User event topic must use the standard three-part topic form, but only the "user/" prefix is mandatory.

Mechanic allows developers several ways to generate custom User events:

* The [Event action](../../core/actions/event.md) can be used with any User event topic
* [Mechanic webhooks](../webhooks.md) may be configured to generate events using any User event topic
* [Custom Shopify webhooks](../shopify/custom-webhooks.md) deliver filtered or customized Shopify webhook events onto a User event topic

### ShopifyQL events

[ShopifyQL events](shopifyql.md) use a topic you choose, like `user/sales/daily_goal`. Choose **Add subscription** → **ShopifyQL events** to select an existing event or click **New** to set one up. Typing a topic alone subscribes the task without setting up a query.

[Set up a daily sales goal](shopifyql.md#try-a-daily-sales-goal) and read the result from `event.data.value`.

## Third-party

### Appstle Subscriptions

* **appstle\_subscriptions/subscriptions/create** — Occurs when a subscription is created.
* **appstle\_subscriptions/subscriptions/activate** — Occurs when a subscription is activated.
* **appstle\_subscriptions/subscriptions/cancel** — Occurs when a subscription is cancelled.
* **appstle\_subscriptions/subscriptions/next\_order\_date\_change** — Occurs when the next order data of a subscription is changed.
* **appstle\_subscriptions/subscriptions/pause** — Occurs when a subscription is paused.
* **appstle\_subscriptions/subscriptions/update** — Occurs when a subscription is updated.
* **appstle\_subscriptions/billings/success** — Occurs when billing for a subscription is successful.
* **appstle\_subscriptions/billings/failure** — Occurs when billing for a subscription fails.
* **appstle\_subscriptions/billings/interval\_change** — Occurs when billing for a subscription changes.

Learn more about the Appstle Subscriptions integration [here](../integrations/appstle-subscriptions.md).

### Judge.me

* **judgeme/review/created** — Occurs when new Judge.me reviews are received. Requires enabling the Mechanic integration within Judge.me; see [Judge.me's integration announcement](https://blog.judge.me/blog/new-integration-mechanic-app).
* **judgeme/review/updated** — Occurs when Judge.me reviews are updated. Requires enabling the Mechanic integration within Judge.me; see [Judge.me's integration announcement](https://blog.judge.me/blog/new-integration-mechanic-app).

### Locksmith

* **locksmith/sessions/ping** — Occurs when a user gains access to a resource on an online store using [Locksmith](https://apps.shopify.com/locksmith?utm_source=mechanic\&utm_medium=learn-mechanic-dev). Learn more [here](topics.md#locksmith).

### Report Toaster

* **report\_toaster/reports/create** — Occurs when a Report Toaster report has been created and is available for download. Learn more [here](../integrations/report-toaster.md#event-topics).
* **report\_toaster/reports/fail** — Occurs when a requested Report Toaster report has failed. Learn more [here](../integrations/report-toaster.md#event-topics).

### Additional apps

Mechanic invites third-party app developers to develop Mechanic integrations, making it easy for developers to use our services together. If you're an app developer interested in this, email [team@usemechanic.com](mailto:team@usemechanic.com).

{% hint style="info" %}
Third-party services can often be connected to Mechanic using [webhooks](../webhooks.md).
{% endhint %}
