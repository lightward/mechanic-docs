# My task is failing because of a permissions problem. Why?

Find the scope named in Shopify’s error message, then open your task in **Advanced mode → Permissions**. Preview the task first if you've edited it.

* If the scope is **Missing** or **Not requested**, [review the task's permissions](../core/tasks/permissions.md#review-task-permissions). A task can still have a **Run task** button while access is missing. Only runs that need that access are affected.
* If the scope is absent, the preview might have skipped the code that needs it. [Use a preview event to demonstrate the missing scope](how-do-i-add-a-shopify-access-scope-to-my-task.md#debugging-steps).
* If the scope is **Granted**, compare the failing action and resource with the permission named in the error. If you still need help, send [Mechanic support](../support.md) the run link and error message.

For a discount webhook, the subscription itself requires `read_discounts`. See [Discount webhooks](../core/tasks/permissions.md#discount-webhooks) if you're also seeing a request for price rule access.

{% hint style="info" %}
As an alternative to previews, you can use the [`{% permissions %}` tag](../platform/liquid/tags/permissions.md) to explicitly declare the scopes your task needs. See [Permissions](../core/tasks/permissions.md) for a full overview of both approaches.
{% endhint %}

{% hint style="info" %}
Having trouble getting your permissions and previews to line up? Try asking in our [community Slack workspace](../resources/slack.md). Sharing your task code there is a good way to get suggestions about how to move forward. :)
{% endhint %}
