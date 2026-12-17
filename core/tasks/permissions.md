---
description: >-
  See which Shopify permissions a task needs, how Mechanic detects them and where to approve access.
---

# Permissions

A Shopify access scope is permission to do something in your store. For example, `read_orders` lets a task read order data and `write_products` lets it change products. Mechanic can detect the scopes a task needs or you can declare them in Liquid. Shopify handles approval.

## Review task permissions

On the dashboard, Mechanic names the features that need access and counts affected **enabled** tasks. Look for **Permissions required** beside a task. **Run task** can still be available because the code that needs a permission might only run for some events.

Open the task in [Advanced mode](../../app/task-editor.md#advanced-mode), preview your changes and choose **Permissions**. Check the status beside each scope.

| Status | What to do |
| --- | --- |
| **Granted** | Mechanic already has this access for the task. |
| **Not requested** | The preview needs a scope that Mechanic hasn't requested yet. If you want to run this task, enable it and save your changes. |
| **Missing** | Save any edits and make sure the task is enabled. Choose **Grant access** to review the request in Shopify, or **Manage permissions** to review access in Mechanic. |

After approval, return to the task and check that the scope shows **Granted**. Open [Settings → Permissions](../../app/settings.md#permissions) to see which tasks and Functions use the same scope and whether Forms needs it too.

## Automatic detection

By default, Mechanic infers the permissions a task needs automatically.

This can happen through:

* Shopify event subscriptions
* Shopify data your task reads in Liquid
* Shopify actions your task generates during [preview](previews/)
* Active [custom Shopify webhooks](../../platform/shopify/custom-webhooks.md) — when an enabled task subscribes to a webhook's `user/...` topic, Mechanic can include that webhook's Shopify topic when determining required scopes.

A [preview](previews/) is Mechanic's safe, non-destructive rendering of your task. Previews are valuable for more than permissions: they show users what the task will do, and they give developers a safe way to verify task behavior. They are still especially important when permission requirements depend on action arguments. For example, mutations like `tagsAdd` or `metafieldsSet` may require different scopes depending on the resource ID used, so realistic preview data still matters.

To get the best results:

* Make sure your preview actions include realistic resource IDs (e.g. `gid://shopify/Product/12345`), especially for mutations like `tagsAdd` or `metafieldsSet` that have multiple potential scope requirements.
* Use [defined preview events](previews/events.md) and [stub data](previews/stub-data.md) to provide your task with realistic sample data during preview.

For full details on how previews work, see [Previews](previews/).

### Discount webhooks

Mechanic requests `read_discounts` for the [Shopify event topics](../../platform/events/topics.md) `shopify/discounts/create`, `shopify/discounts/update`, `shopify/discounts/delete`, `shopify/discounts/redeemcode_added` and `shopify/discounts/redeemcode_removed`.

For example, a task that only logs the data from `shopify/discounts/update` needs `read_discounts`. Subscribing to that event alone doesn't require `read_price_rules`. If you see that scope, check for a separate price rule lookup or an explicit declaration. Changing a discount can also require `write_discounts`.

## Explicit declaration with `{% permissions %}`

You can declare the exact scopes your task needs directly in your task code using the `{% permissions %}` tag:

```liquid
{% permissions %}
read_orders
write_products
{% endpermissions %}
```

An explicit declaration adds scopes to the permissions Mechanic detects. It can help in these cases.

* Your task's permissions are hard to infer automatically
* You want to be explicit about what your task needs
* Your task uses scopes that aren't easily demonstrated during preview

For full syntax details, see the [`permissions` tag reference](../../platform/liquid/tags/permissions.md).

## When to use which

**Automatic detection** works well for many tasks out of the box, especially when the task's subscriptions, Shopify data access, and previewed actions clearly demonstrate its intent.

**Explicit declaration** is simpler when permissions are hard to infer, when Mechanic fails to detect a permission your task needs, or when setting up realistic previews would be more work than just listing the scopes directly.

Both approaches are valid, and you can choose whichever fits your task best.

## Permissions for other Mechanic features

Task requirements share an access approval flow with other Mechanic features. The [Permissions page](../../app/settings.md#permissions) shows why each scope is needed.

Saving a [storefront form](../../app/forms.md) adds `read_themes` so Mechanic can find its saved placements in Shopify themes. This includes draft forms. Reading placements does not change theme files, and form delivery continues to work while you approve access. Deleting your last form removes this requirement unless another feature or task still needs it; that does not automatically revoke access already granted in Shopify.

[Dropdowns connected to a collection](../../app/forms.md#use-a-shopify-collection-in-a-dropdown) and [visibility conditions](../../app/forms.md#choose-when-a-form-appears) that select a product, variant, or collection also require `read_products`. Both the saved draft and published form count. Removing a selection from the draft leaves the requirement in place while the published form still uses it. Customer sign-in and tag conditions are evaluated by the theme and do not add customer API scopes.

Forms uses Mechanic’s app access for placement discovery and these resource checks. It does not add these scopes to a custom Shopify API token supplied for your tasks.

Saving a [Function](../functions.md#publish-your-rule) adds the Shopify permission for its type. For example, a discount needs `write_discounts`. A discount restricted to [Shopify customer segments](../functions.md#limit-a-discount-to-customer-segments) also needs `read_customers` so Mechanic can verify the segments at publication. Rules that select products or POS locations can require `read_products` or `read_locations`. Both the saved draft and the live rule count. Mechanic lists the Functions that need each scope in **Settings → Permissions**.

## Troubleshooting

If your task is failing because of a missing permission, see [My task is failing because of a permissions problem](../../faq/my-task-is-failing-because-of-a-permissions-problem.md) for debugging steps. For general questions about managing Shopify scopes, see [How do I add a Shopify access scope to my task?](../../faq/how-do-i-add-a-shopify-access-scope-to-my-task.md)
