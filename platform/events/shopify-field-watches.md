---
description: Run a Mechanic task when a particular Shopify field changes, such as a variant price, a product’s status or an order’s tags.
---

# Watch Shopify fields

Want to run a task when a variant’s price changes? Add one line to **Subscriptions**.

```text
shopify/variants/change watch:price
```

An edit to the variant’s price runs the task. Editing only its title leaves the task alone.

**Preview availability** — These topics are available to selected shops. In the [task editor](../../app/task-editor.md), open **Advanced mode** → **Code** → **Add subscription** and search for `shopify/variants/change`. If the topic is missing, keep using your existing subscriptions.

## Try a price watch

1. Select `shopify/variants/change`. In **Watch fields**, choose **price** and click **Add subscription**. You can also paste the line above.
2. Put this Liquid in the task’s code to log the variant ID and price.

   ```liquid
   {% log variant.id, variant.price %}
   ```

3. Preview the task to see sample data. To check a real delivery, save and enable the task on a test shop. Change one price on a draft product, then look at the task’s activity. Restoring the price is another change and can run the task again.

## Choose when the task runs

Select several fields to run when **any** of them changes. For example, add a five-minute [delay](../../core/tasks/subscriptions.md#offsets) and watch both prices on one line.

```text
shopify/variants/change+5.minutes watch:price,compareAtPrice
```

If both fields change in one delivery, this line runs once. Two separate matching lines give you two runs. Changes to several variants can arrive separately.

The field names are case-sensitive. Use **Watch fields** in the editor or [browse all watch fields by topic](shopify-watch-fields.md). Here are examples for all seven topics in the preview.

| When to run | Subscription |
| --- | --- |
| Product status or an option changes | `shopify/products/change watch:status,options.*` |
| A variant’s price or inventory policy changes | `shopify/variants/change watch:price,inventoryPolicy` |
| A variant is added to an existing product | `shopify/variants/create` |
| A variant is removed from an existing product | `shopify/variants/delete` |
| An inventory item’s SKU or tracking setting changes | `shopify/inventory_items/change watch:sku,tracked` |
| An order’s tags change | `shopify/orders/change watch:tags` |
| A customer’s tags change | `shopify/customers/change watch:tags` |

Each `/change` topic needs at least one field. Leave `watch:` off variant creation and deletion. A new variant’s initial price doesn't count as a price change. For stock quantities at a location, keep using your [inventory level subscriptions](topics.md#shopify).

For a narrower product watch, choose `options.name` for option renames. Use `options.*` to include supported changes under options, including adding or removing an option.

## Read the event in Liquid

The fields you watch determine **when the task runs**. Each topic has its own set of values available to Liquid. Adding a watch doesn't add the field’s value to the event.

* `event.topic` is the base topic, such as `shopify/variants/change`.
* `event.data.changed_fields` lists changed paths, such as `price` or `options.optionValues.name`. To see Shopify’s original paths grouped by `added`, `updated` and `removed`, inspect `event.data.fields_changed`.
* Use `variant.compare_at_price` and `variant.inventory_policy` in Liquid even though the watch names are `compareAtPrice` and `inventoryPolicy`. Other examples include `product.status`, `inventory_item.tracked`, `order.tags` and `customer.tags`.

The values come from a Shopify query and reflect the resource at the time of that query. Previous values aren't included. For a deleted variant, use `variant.id` and `product.id`. If you need more data, use the resource ID in a [Shopify query](../../core/shopify/).

### Watch one metafield

For a product, variant, order or customer, enter the namespace and key in **Metafield namespace and key**. For example, enter `custom.rating` to get this product subscription.

```text
shopify/products/change watch:metafield.custom.rating
```

Use `event.data.metafield.action` to tell whether the metafield was `added`, `updated` or `removed`. Query the owner if you need the metafield’s current value.

## Keep existing tasks working

Existing subscriptions continue to work. Adding a price watch alongside `shopify/products/update` can run the same task twice for one edit. Before switching, check whether your task also needs other changes or fields from the original webhook. A watch only receives future changes.

For example, a task that flags **published products with zero-price variants** may also need to run when a product becomes published. Its price could already be zero. Keep the [library task’s filtered webhook](../../resources/task-library/custom-webhook-imports.md) for that case.

For a rule like “only metaobjects of type book,” use a [custom Shopify webhook](../shopify/custom-webhooks.md). You can [share the webhook between tasks](../../core/tasks/shared-events.md).
