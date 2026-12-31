# How do I add a Shopify access scope to my task?

If you're reading this page, you might have encountered an error like this one:

{% code overflow="wrap" %}

```
{"message": "Access denied for metaobject field. Required access: `read_metaobjects` access scope."}
```

{% endcode %}

A [task preview](../core/tasks/previews/) helps Mechanic detect the scopes to request. Shopify grants access after approval.

## Debugging steps

1. Preview the task in the code editor and open **Permissions**. Look for the scope in Shopify's error, such as `read_metaobjects`.
2. If the scope appears as **Missing** or **Not requested**, [review the task's permissions](../core/tasks/permissions.md#review-task-permissions). Save and enable the task when you're ready to use it, then follow the access prompt.
3. If the scope is absent, add a [preview event](../core/tasks/previews/events.md) that reaches the code that needs it. For a mutation such as `tagsAdd`, include an example ID for the right resource type.
4. Preview again. If you still can't account for the missing scope, isolate the relevant code in an unsaved test task and share a minimal example with [Mechanic support](../support.md). Remove private data and credentials first.

{% hint style="info" %}
As an alternative to previews, you can use the [`{% permissions %}` tag](../platform/liquid/tags/permissions.md) to explicitly declare the scopes your task needs. See [Permissions](../core/tasks/permissions.md) for a full overview of both approaches.
{% endhint %}

## Getting more help

The best place to compare code-level notes is [**our community Slack workspace**](../resources/slack.md). Join up, start a thread, and share your code in the new thread.

If your issue is time-sensitive, [**get help from a professional Mechanic partner**](https://partners.mechanic.dev/).
