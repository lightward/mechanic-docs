---
description: >-
  Test Mechanic tasks safely before they run on real data — preview actions, request Shopify permissions, and define sample events.
---

# Previews

Use a [preview event](events.md) to see how a task responds to a particular input. Mechanic renders the Liquid and shows the actions it would propose without performing them. The preview also helps Mechanic identify the Shopify permissions your task needs.

You can [check the expected outcome](events.md#check-what-your-task-would-do) of each event as you edit. For example, verify that a paid order proposes one email and that a cancelled order proposes none. You can also preview a local task file using the [Mechanic CLI](../../../platform/mechanic-cli.md#preview-locally) without saving the task to your shop.

## Does previewing a task send an email?

No. Previewing a task shows the proposed [Email action](../../actions/email.md) without sending anything. You can open **Expand preview** to read the message safely.

**Send a copy** sends a real email to the address you enter, [without attachments](../../../faq/how-do-i-preview-email-attachments.md). To inspect the email without sending it, leave the address blank and close the preview when you’re done.

## When a preview is unavailable

If the shop is sending too many preview requests, the editor clears the old results and waits before trying again. You can keep editing. Mechanic retries only the latest draft, up to three times automatically. It respects the server’s requested wait and increases the delay after repeated rate limits.

If you see **Preview unavailable**, choose **Retry preview**. This retries the preview only. It doesn’t save your changes or run live actions. Wait for fresh results before relying on the proposed actions or permissions.

The editor and the API share the shop’s [preview limits](../../../platform/mechanic-task-sync-api.md#rate-limits-and-errors). If a tool is also previewing on every keystroke, have it wait until you pause typing.

{% hint style="info" %}
**Task previews cannot access the Mechanic cache or the Shopify Admin API.** This restriction is made to increase the predictability and performance of task previews.

To provide tasks with relevant sample data during preview, developers can [define preview events](events.md) (to construct relevant scenarios at the event level) or use [stub data](stub-data.md) (to swap in predefined values for [environment variables](../code/environment-variables.md), or for the results of data that would otherwise come from the Mechanic cache or the Shopify Admin API).
{% endhint %}

## Purposes

A preview has three critical purposes:

1. Showing the user that the task will do what they expect it to do
2. Showing the task developer that the task code is functioning as intended
3. Showing the Mechanic platform what permissions the task requires

### For users

Core to the design of Mechanic is the idea that we can make it easy to make it easy – in this case, making it easy for developers to show their users what a Mechanic task can be expected to do.

By rendering preview actions, a task can prove to the user that it is interpreting their configuration as they intended. For example, by rendering a preview [Email](../../actions/email.md) action, a task can show the user that their configured email content is appearing as expected inside the email body. This increases trust in the task, and allows users confidence in the task's outcome, even before the task processes a live event.

### For developers

Developers may think of previews as a sort of test, using preview actions to prove that their task code is functioning as intended. A quality task will exercise all of its code in response to a preview event; doing so gives the developer instant feedback on task results, without actually having to run the task with a live event.

### For Mechanic

At the platform level, Mechanic uses previews to determine what permissions a task requires.

Mechanic gets this information from the actions that a task generates during preview, as well as from analysis of the Liquid lookups and GraphQL queries that a task uses during runtime.

For example, if a task renders a [Shopify](../../actions/shopify.md) action containing a [customerCreate](https://shopify.dev/api/admin-graphql/latest/mutations/customercreate) mutation, Mechanic will prompt the user to grant access to the `write_customers` Shopify OAuth scope. If Mechanic observes a task using `shop.customers`, or observes the [shopify](../../../platform/liquid/filters/#shopify) filter receiving a customer-related GraphQL query, it will prompt for the `read_customers` scope.

{% hint style="warning" %}
Some GraphQL mutations have multiple potential scope requirements, like [tagsAdd](https://shopify.dev/api/admin-graphql/latest/mutations/tagsadd) or [metafieldsSet](https://shopify.dev/api/admin-graphql/latest/mutations/metafieldsset). Because the requirements of these mutations hinge on their arguments, make sure that your preview actions are rendered with realistic ID strings (e.g. `id: "gid://shopify/Product/12345"`). Mechanic will look for these IDs to determine what scopes to request.
{% endhint %}

## Sources

The editor generates at least one temporary preview event for every topic the task subscribes to. It uses all the [events you define](events.md) for that topic. If you haven’t defined any, it looks for a recent matching event from your shop, then falls back to Mechanic’s sample data when available.

The [task sync API](../../../platform/mechanic-task-sync-api.md#checking-preview-results) and CLI skip the shop’s recent events. Define your own examples to use the same inputs in the editor and the CLI.

## Detecting preview events

A preview event is identical to a live event in all respects but one: it contains a `preview` attribute, set to `true`, identifying it as a preview event.

{% hint style="warning" %}
For live events, the `preview` attribute does not exist. This means that `event.preview == false` is not a valid way to detect a live event. Instead, use `event.preview != true`, or `event.preview == nil`.
{% endhint %}

{% tabs %}
{% tab title="Task code" %}
```liquid
{% if event.preview %}
  {% log "This is a preview event, generated by Mechanic." %}
{% else %}
  {% log "This is a live event, received by Shopify." %}
{% endif %}

{% if event.preview != true %}
  {% log "This is a live event, received by Shopify." %}
{% else %}
  {% log "This is a preview event, generated by Mechanic." %}
{% endif %}
```
{% endtab %}
{% endtabs %}

A preview event's data is taken from the Mechanic account's event history, providing a realistic sample of the data a task can expect to see. (If the account history has no events for a given topic just yet, Mechanic will attempt to use anonymous sample event data of its own.)

## Rendering preview actions

A developer can choose between rendering static and dynamic preview actions. Static preview actions are hard-coded, written to appear whenever `event.preview` is true. Dynamic preview actions are the result of the task code running normally, using event data in preview in the same way that it would use that event data with a live event. Because dynamic preview actions are the result of meaningfully exercising the task's code, they can provide a good indicator of how the task will behave with a live event. By contrast, static preview actions do not provide useful feedback on how a task is coded.

### Static preview actions

A static preview action is rendered in direct response to `event.preview`. In general, it's better to use [dynamic preview actions](./#dynamic-preview-actions), but an understanding of both techniques is useful.

In the following example, a static preview action demonstrates that the task intends to tag incoming orders with "web". In actuality, the task's intent is to only tag orders that arrive via the Online Store channel; because the task can't be sure whether or not the preview event will contain such an order, a static preview action is used to ensure that a preview event always results in a tagging action.

Branching a task like this has two problems:

1. The actual condition of the task is not exercised during preview. The task will need to be tested with live orders from multiple channels, in order to verify that the task works properly.
2. Duplicating code makes it easier for one copy of the code to fall out of date. By using completely different code for the preview and live actions, it becomes easier for developers to forget to keep the two copies in sync as the task evolves.



```liquid
{% if event.preview %}
  {% action "shopify" %}
    mutation {
      tagsAdd(id: "gid://shopify/Order/1234567890", tags: "web") {
        userErrors { field, message }
      }
    }
  {% endaction %}
{% elsif order.source_name == "web" %}
  {% action "shopify" %}
    mutation {
      tagsAdd(id: {{ order.admin_graphql_api_id | json }}, tags: "web") {
        userErrors { field, message }
      }
    }
  {% endaction %}
{% endif %}
```

**Subscriptions**

```
shopify/orders/create
```

### Dynamic preview actions

A dynamic preview action is the natural result of exercising a task's code as completely as possible, without adding any business logic that responds to `event.preview`. Put another way, the idea is to make the preview (that appears during task editing) look as similar to a live event as possible.

{% code title="Example" %}
```liquid
{% if some_evaluated_condition %}
  {% action "shopify" %}
    mutation {
      tagsAdd(id: {{ order.admin_graphql_api_id | json }}, tags: "web") {
        userErrors { field, message }
      }
    }
  {% endaction %}
{% endif %}
```
{% endcode %}

There are two techniques available for "steering" the task towards desired outcomes during preview.

1. Use [**defined preview events**](events.md) to control preview event data, without ever having to add preview-related code to the task itself. This is the cleanest way to control data provided by the event during preview.
2. Use [**stub data**](stub-data.md) to dynamically swap in preview-friendly values. This is generally not necessary for preview _event_ data, but may be necessary when querying Shopify for data during a task: because the Shopify API is disabled during preview, using stub data can be useful for swapping in realistic values that _would_ be returned during a live run.
