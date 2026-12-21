---
description: Create, edit, and test Mechanic tasks — configure options in Basic mode or write Liquid code in Advanced mode.
---

# Task editor

The task editor is where you configure and write Mechanic [tasks](../core/tasks/). It has two modes: **Basic** for adjusting a task's settings, and **Advanced** for editing code, testing with preview events, and managing runtime behavior.

Switch between modes using the **Advanced/Basic mode** toggle in the page actions menu. You can set your default in [Settings](settings.md).

{% hint style="info" %}
If you're using tasks from the [task library](../resources/task-library/) and only need to adjust their settings, Basic mode is all you need. Advanced mode is for writing or editing task code.
{% endhint %}

## Basic mode

<figure><img src="../.gitbook/assets/basic_task_mechanic.jpg" alt="The task editor in Basic mode, showing options and documentation"><figcaption></figcaption></figure>

Basic mode displays the task's settings and documentation, with no code visible. Use it to configure a task's [options](../core/tasks/options/) — the fields that control how the task behaves (e.g., which tag to apply, which email to send to).

## Advanced mode

<figure><img src="../.gitbook/assets/advanced_task_mechanic.jpg" alt="The task editor in Advanced mode, showing the code tab with subscriptions, Liquid editor, options sidebar, and preview"><figcaption></figcaption></figure>

Advanced mode provides a tabbed editor with a sidebar showing **Options** and a live **Preview** of the actions your task will perform based on your code.

### Code tab

The main editing surface:

* **Subscriptions** — the topics that trigger this task, one per line. Add an [offset](../core/tasks/subscriptions.md#offsets) like `shopify/orders/create+1.hour` to wait an hour.
* **Code** — the task's [Liquid code](../platform/liquid/), written in Mechanic's implementation of the Liquid language (related to but distinct from Shopify theme Liquid)

#### Add a subscription

Click **Add subscription** to search by name or topic. Choose **Shopify events** for an order or product change, or **Mechanic events** for a manual trigger or schedule. Selecting an event adds its topic to **Subscriptions**. If you already know the topic, you can type it directly.

![The Add subscription menu in the task editor, with search and five event groups](../.gitbook/assets/subscription-dropdown-menu.jpg)

On shops with the [Shopify field watches preview](../platform/events/shopify-field-watches.md), choose a change topic and select the fields in **Watch fields**. For example, choosing **price** for `shopify/variants/change` adds `shopify/variants/change watch:price`.

You can also select an existing [Mechanic webhook](../platform/webhooks.md), [custom Shopify webhook](../platform/shopify/custom-webhooks.md) or [ShopifyQL event](../platform/events/shopifyql.md). To create one, open the group, choose **New**, and give it an unused topic. Click **Add to task** and save the task. Other tasks can then [subscribe to the same topic](../core/tasks/subscriptions.md#add-a-subscription).

Manage shared events and webhooks in [Settings](settings.md). Removing a subscription from one task leaves the shared setup in place.

When a subscription uses a `user/...` topic backed by a [custom Shopify webhook](../platform/shopify/custom-webhooks.md), the task editor shows the matching webhook source and status. It also warns when a `user/...` subscription looks like it should be backed by a custom Shopify webhook but no enabled source is receiving, and when a native `shopify/...` subscription would conflict with an enabled unfiltered custom Shopify webhook.

<figure><img src="../.gitbook/assets/custom-shopify-webhook-task-editor.png" alt="The Mechanic task editor showing a user topic backed by a custom Shopify webhook source"><figcaption></figcaption></figure>

### Preview events tab

Create test events to see how your task will behave without affecting real data. You can define multiple preview events per topic to test different scenarios, label them with descriptions, and use [stub data](../core/tasks/previews/stub-data.md) (hardcoded sample data that stands in for real API responses) to mock Shopify API responses. The task [preview](../core/tasks/previews/) updates automatically as you edit, showing generated actions, errors, and any Shopify permission changes.

You can set an **Expected outcome** for each example to check which actions your task proposes. [Try a paid order example](../core/tasks/previews/events.md#check-what-your-task-would-do).

### JavaScript tab

Add JavaScript that runs in your customers' browser on the online storefront or order status page. Most tasks don't use this — it's for tasks that need client-side interactivity.

### Runtime tab

* **Shopify Admin API version** — which [API version](../core/shopify/api-versions.md) the task uses
* **Perform action runs in sequence** — by default, Mechanic runs all of a task's actions in parallel. Enable this to run them one at a time, which is useful when later actions depend on earlier ones.
* **Halt the sequence when one fails** — stop processing remaining actions if one fails

### Permissions tab

Preview your draft to see each required Shopify scope marked **Granted**, **Missing**, or **Not requested**. For a saved, enabled task, choose **Grant access** or **Manage permissions** when prompted. See [Review task permissions](../core/tasks/permissions.md#review-task-permissions).

### Docs & Tags tab

Add tags to organize your task, and write Markdown documentation with a live preview.

## Page actions

The actions menu in the page header includes:

* **Events** — view all events processed by this task
* **Help** — open task-specific help and support options
* **Import** — paste a JSON task export. Learn more in [Import and export](../core/tasks/import-and-export.md).
* **Export** — copy this task as JSON. Learn more in [Import and export](../core/tasks/import-and-export.md).
* **Duplicate** — create a copy of the task
* **Versions** — view and restore previous versions of the task
* **Advanced mode / Basic mode** — switch between editor modes

## Running a task

If your task subscribes to `mechanic/user/trigger`, `mechanic/user/text`, or `mechanic/user/form`, a **Run task** button appears in the page header.

* **Trigger tasks** run immediately with one click
* **Text tasks** prompt for a text input
* **Form tasks** show a form with fields defined by the task's [user form](../core/tasks/user-form.md) options
