---
description: Set up a filtered Shopify webhook once, use it in several tasks and take its settings to another shop with a task export.
---

# Share events between tasks

Two tasks in the same shop can listen to one webhook. To move a task to another shop, take its setup with you and choose a webhook there.

**Preview availability** — On selected shops, a task can include the setup it needs for a filtered [custom Shopify webhook](../../platform/shopify/custom-webhooks.md) or [ShopifyQL event](../../platform/events/shopifyql.md). A [field watch](../../platform/events/shopify-field-watches.md) travels with the subscription line and needs no separate setup.

## Share a Books webhook

Suppose you want one task to log book updates and another to notify your team. Both tasks subscribe to the same topic.

```text
user/books/updated
```

In the first task, choose **Add subscription** → **Custom Shopify webhooks** → **New**. If your shop has a metaobject definition with the type `book`, use these settings.

| Setting | Value |
| --- | --- |
| Name | Book updated |
| Event topic | `user/books/updated` |
| Shopify topic | `shopify/metaobjects/update` |
| Filter | `type:book` |
| Include fields | `id, type, handle` |

Click **Add to task** and save. In the second task, choose **Book updated** from **Custom Shopify webhooks**. Both tasks can now respond to the same delivery. Removing either task leaves the shop’s webhook in **Settings**. Check which tasks use it before changing its filter or fields.

## Move a task to another shop

1. Open the original task and use **Export**. Check for `shopify_webhooks` or `shopifyql_events` in the JSON. A `user/...` line alone only tells a task where to listen. Several sources can send events to that topic, so Mechanic doesn't infer a webhook from the topic. If the definition is missing, set up the source separately in the destination shop.
2. Start a **new blank task** in the destination shop and choose **Import**. Paste the JSON into **Import task**. Use the single-task editor for files with shared events. Bulk import and overwriting an existing task can't set them up.
3. Under **Set up Shopify webhooks**, check the Shopify topic, filter and included fields. Choose **Use existing webhook** for a compatible webhook or **Create webhook** when a new one is needed. Check the suggested topic if the original is taken. For a ShopifyQL event, review the report and threshold.
4. Preview, then save. Previewing creates nothing. The imported task starts disabled. Confirm the setup and permissions before enabling it.

If an existing webhook has the same Shopify topic and filter but different fields, review it in **Settings**. Changing a shared webhook can affect every task that uses it. Mechanic leaves it unchanged during installation.

The task carries the settings needed to create a source in another shop. The shop keeps the live webhook or report. Incoming [Mechanic webhook](../../platform/webhooks.md) URLs stay with the original shop.

## Books task JSON

You can try the example with this task. It logs the book ID and handle. The `shopify_webhooks` entry describes the required source. You choose how to connect it during installation.

```json
{
  "name": "Log book updates",
  "docs": "Log the ID and handle when a book changes. Choose an existing matching webhook or create one before saving. This task only logs data.",
  "subscriptions_template": "user/books/updated",
  "subscriptions": ["user/books/updated"],
  "options": {},
  "script": "{% log event.data.id, event.data.handle %}",
  "shopify_webhooks": [
    {
      "name": "Book updated",
      "shopify_topic": "shopify/metaobjects/update",
      "event_topic": "user/books/updated",
      "filter": "type:book",
      "include_fields": ["id", "type", "handle"],
      "metafield_namespaces": [],
      "metafields": []
    }
  ],
  "preview_event_definitions": [
    {
      "description": "A book was updated",
      "event_attributes": {
        "topic": "user/books/updated",
        "data": {"id": 42, "type": "book", "handle": "a-book"}
      }
    }
  ]
}
```

For a local project, see [install a task with shared events using the CLI](../../platform/mechanic-cli.md#install-a-task-with-shared-events).
