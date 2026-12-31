---
description: Configure a task, edit Liquid code, or build and test a task with your own AI. Use Ask Mechanic for help in the app.
---

# Task editor

Choose **Configure** to adjust a task’s options or **Edit code** to work on its Liquid, subscriptions, preview events and runtime settings. The page header shows the action that switches views. If space is tight, look under **More actions**.

Mechanic remembers your choice for saved tasks and tasks from the [task library](../resources/task-library/). You can also set your preference in [Settings](settings.md#user). A new blank task always opens in the code editor.

## Build with AI

When available, choose **Build with AI** above the library on **Add task** or beside **Code** in the task editor. Opening it doesn’t send anything.

* **Use your own AI (recommended for developers)** is selected by default. Use Claude Code, Codex, Gemini CLI or another coding tool that can run terminal commands. [Set up the CLI and skills](../resources/tutorials/build-a-task-with-claude-code-or-codex.md) and choose **Copy prompt**. Paste it into your coding tool in a private project. It includes the shop domain and, for a saved task, its ID. Unsaved edits stay in the browser. Pulling a task can put its code and settings on disk.
* **Ask Mechanic** lets you get help inside the app. Edit the suggested prompt and choose **Send to Ask Mechanic** to start a new chat. The editor doesn’t attach your task code or settings automatically.

Review any personal connection in Shopify. It grants access to private event history and direct publishing for up to 24 hours. The starter prompt asks for local changes and tests only. To [debug a failed event](../resources/tutorials/debug-a-task-with-claude-code-or-codex.md), start from the event instead.

<a id="basic-mode"></a>

## Configure

<figure><img src="../.gitbook/assets/basic_task_mechanic.jpg" alt="The configuration view, showing options and documentation"><figcaption></figcaption></figure>

This view shows the settings and documentation for a task. Use it to configure a task's [options](../core/tasks/options/) — the fields that control how the task behaves (e.g., which tag to apply, which email to send to).

### Set up your first task without code

Try **Auto-tag a customer's first order** from the task library.

1. Search for **first order**, open the task and choose **Set up task**. If you need help, choose **Ask Mechanic about setup**. You can edit the question before sending it.
2. Enter `First order` in **Order tag to add**. Review **Preview** to see the proposed action. A preview doesn’t change any orders.
3. Leave **Enabled** on and save when you’re ready to tag future first orders. To save without turning the task on, switch **Enabled** off first. If Shopify permissions are missing, review them before expecting the task to run.
4. After a new order comes in, choose **View task events** and open the event. Check the task run and its actions, or [ask what happened](ask-mechanic.md#did-my-task-do-what-i-expected). For a customer's first order, check the tag on the order in Shopify. For a returning customer, a successful run with no tagging action is expected.

On a saved task, open **How to check a run** for guidance. Some tasks wait for a schedule or an event. Others have a **Run task** button that can make real changes.

<a id="advanced-mode"></a>

## Edit code

<figure><img src="../.gitbook/assets/advanced_task_mechanic.jpg" alt="The code editor, showing the code tab with subscriptions, Liquid editor, options sidebar, and preview"><figcaption></figcaption></figure>

Changing the code of a library task makes your copy a [custom task](../custom-help.md). The code editor has tabs and a sidebar showing **Options** and a live **Preview** of the actions your task will perform based on your code.

### Code tab

The main editing surface:

* **Subscriptions** — the topics that trigger this task, one per line. Add an [offset](../core/tasks/subscriptions.md#offsets) like `shopify/orders/create+1.hour` to wait an hour.
* **Code** — the task's [Liquid code](../platform/liquid/), written in Mechanic's implementation of the Liquid language (related to but distinct from Shopify theme Liquid)

#### Add a subscription

Click **Add subscription** to search by name or topic. Choose **Shopify events** for an order or product change, or **Mechanic events** for a manual trigger or schedule. Selecting an event adds its topic to **Subscriptions**. If you already know the topic, you can type it directly.

![The Add subscription menu in the task editor, with search and five event groups](../.gitbook/assets/subscription-dropdown-menu.jpg)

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
* **Edit code** or **Configure** switches views. Older instructions call these Advanced and Basic mode.

## Running a task

If your task subscribes to `mechanic/user/trigger`, `mechanic/user/text`, or `mechanic/user/form`, a **Run task** button appears in the page header.

* **Trigger tasks** run immediately with one click
* **Text tasks** prompt for a text input
* **Form tasks** show a form with fields defined by the task's [user form](../core/tasks/user-form.md) options
