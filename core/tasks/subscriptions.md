---
description: "Configure Mechanic task subscriptions to respond to Shopify webhooks, scheduled events, and custom triggers — with optional time delays."
---

# Subscriptions

A task **subscription** is the expression of a task's intent to receive certain [**events**](../events/), filtering by [**topic**](../events/topics.md). Each subscription starts with a topic. You can add a time **offset** to delay the run. Some Shopify topics also let you choose which fields to watch.

A task may have any number of subscriptions.

![](<../../.gitbook/assets/Screen Shot 2022-05-05 at 10.09.07 AM.png>)

## Add a subscription

In the code editor, click **Add subscription** to search by name or topic. Pick a result to add its topic to **Subscriptions**. You can still type topics directly, one per line.

![The Add subscription menu in a task, with search and five groups of events](../../.gitbook/assets/subscription-dropdown-menu.jpg)

| If you want the task to run when… | Choose |
| --- | --- |
| Shopify creates an order or updates a product | **Shopify events** |
| A specific field changes, like a variant’s price | [Shopify field watches](../../platform/events/shopify-field-watches.md) under **Shopify events** (preview) |
| You run a task manually or on a schedule | **Mechanic events** |
| Another system sends data to a URL | [Mechanic webhooks](../../platform/webhooks.md) |
| Shopify sends a filtered webhook or selected fields | [Custom Shopify webhooks](../../platform/shopify/custom-webhooks.md) |
| Today’s sales reach a goal in Shopify Analytics | [ShopifyQL events](../../platform/events/shopifyql.md) |

For example, `shopify/variants/change watch:price,compareAtPrice` runs once per delivery when either price changes. [See all seven preview topics](../../platform/events/shopify-field-watches.md#choose-when-the-task-runs).

Inside either webhook group or **ShopifyQL events**, pick an existing entry or click **New**. Give a new entry its own unused `user/...` topic. Click **Add to task**, then save the task to create it in **Settings**. Previewing a task doesn't create anything.

Several tasks can [share a topic](shared-events.md). Removing a subscription from one task leaves the shop's webhook or ShopifyQL event available to the others. If several webhooks already send events to one topic, subscribing once receives deliveries from all active webhooks on that topic.

{% hint style="info" %}
Subscriptions to `user/...` topics may be backed by a [custom Shopify webhook](../../platform/shopify/custom-webhooks.md), which sends Shopify-side filtered or trimmed deliveries onto a Mechanic topic of your choosing. Events arriving from a custom Shopify webhook carry `event.shopify_topic` (the source Shopify topic in canonical form, e.g. `shopify/products/update`) and have `event.source` set to `custom_shopify_webhook_subscription:<uuid>`. Mechanic also builds the usual Shopify subject variable from the source topic, such as `product` for `shopify/products/update` or `metaobject` for `shopify/metaobjects/update`.
{% endhint %}

## Delays

... are accomplished using subscription offsets, as described below. This heading is here for folks searching for a way to delay their tasks. ;)

## Offsets

A subscription offset (sometimes called a delay) defines the amount of time a task should wait or delay (!!) before responding to the incoming event. It's the easiest way to add a delay to a task's subscription to a specific topic. (For finer control over event timing, try using the `run_at` option of the [Event action](../actions/event.md).)

Subscription offsets are appended to the subscription topic, and are of the form "+1.hour". Offsets may be given using seconds, minutes, hours, days, weeks, months, or years. There is no limit to how large the subscription offset may be.

**A subscription with an offset looks like `shopify/customers/create+1.hour`.**

To learn more about scheduling work with Mechanic, see [Scheduling](../runs/scheduling.md).

{% hint style="success" %}
In practice, large offsets can make debugging difficult! If you're thinking about work to be done weeks or months or years from now, consider running an hourly or daily task that scans for work that's due to be done, instead of scheduling tasks for the distant future.
{% endhint %}

{% hint style="info" %}
In some cases, the first task run on a new mechanic/scheduler/daily task may not be performed when expected.

To illustrate: if a user creates a task at 9am Monday, subscribing to mechanic/scheduler/daily+10.hours, they will have to wait until _the following midnight_ before the mechanic/scheduler/daily event is created. When that event's run is performed, the task's subscription offset will be calculated and applied, and the task run will be enqueued for 10 hours later. This means that the task will run for the first time on 10am Tuesday, _not_ 10am Monday.
{% endhint %}

{% hint style="warning" %}
The \[Shopify variables]\(code/environment-variables.md#shopify-variables) available to tasks always contain data drawn from the event itself. If a task has a offset event subscription, this data may be outdated by the time the task runs.

To reload the data in a Shopify variable, use something like this:

```liquid
{% unless event.preview %}
  {% assign customer = customer.reload %}
{% endunless %}
```

Remember, Mechanic does not permit access to the Shopify API during [event preview](previews/). Using this `unless` statement ensures that reloading only happens during a live event.
{% endhint %}

## Using Liquid

A task's subscriptions are parsed for Liquid, at the time the task is saved. Combined with [**task options**](options/), this is an opportunity to generate subscriptions based on user configuration, adding or removing subscriptions based on the user's choice, or adjusting subscription offset based on a user-entered value.

One subscription is permitted per line. Blank lines and leading/trailing whitespace are permitted.

### Examples

{% tabs %}
{% tab title="Conditional subscription" %}

```liquid
shopify/orders/create

{% if options.send_email_when_order_cancelled__boolean %}
  shopify/orders/cancelled
{% endif %}
```

{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Dynamic offset" %}

```liquid
shopify/orders/paid+{{ options.days_to_wait_before_followup__number_required }}.days
```

{% endtab %}
{% endtabs %}

{% tabs %}
{% tab title="Optional offset" %}

```liquid
shopify/customers/create{% if options.wait_one_hour__boolean %}+1.hour{% endif %}
```

{% endtab %}
{% endtabs %}
