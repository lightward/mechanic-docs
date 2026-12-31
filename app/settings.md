---
description: Configure your Mechanic account — contact email, Shopify permissions, outbound email, webhooks, integrations, and more.
---

# Settings

The Settings page is organized into sections, accessed from the sidebar on the left or a dropdown on smaller screens. General and User cover common account preferences; the rest only matter if you're using the feature they're named after.

<figure><img src="../.gitbook/assets/mechanic-settings.png" alt="The Mechanic Settings page, organized by section"><figcaption></figcaption></figure>

## General

* **System contact email** — receives Mechanic system notifications, like rate limit alerts or platform maintenance announcements. Supports multiple addresses separated by commas.
* **Read all orders** — by default, Mechanic accesses the last 60 days of order history. Enable this if you have tasks that need to search older orders. Learn more in [Read all orders](../platform/shopify/read-all-orders.md).
* **Subscription** — your current plan and billing status.

## User

* **Open tasks in the code editor by default** controls which [task editor](task-editor.md) view opens. Choosing **Configure** or **Edit code** on a saved or library task updates this preference. Blank tasks always open in the code editor.
* **Show shop identity banner** — display a banner identifying the current shop (helpful when managing multiple stores)
* **Use dark theme for code editor** — apply a dark theme to all code editors in the app

## Permissions

Open **Settings → Permissions** to see the access your store uses. Under **Required access scopes**, find a scope and follow the links to the tasks, Functions or [custom Shopify webhooks](../platform/shopify/custom-webhooks.md) that need it. **Available access scopes** shows the access already available. You can also [check each scope in the task editor](../core/tasks/permissions.md#review-task-permissions).

If Mechanic needs more access, choose **Grant access** when prompted and review the request in Shopify. If you use a custom Shopify API token for tasks and see **Manage permissions**, check the missing scopes here, update the custom app's access in Shopify, then choose **Re-check Mechanic’s access**. If you see **Update access** for unused scopes, you can review and remove access that Mechanic no longer needs.

Saved [storefront forms](forms.md) also require permission to read themes, so Mechanic can show where each form is placed. [Dropdowns connected to a collection](forms.md#use-a-shopify-collection-in-a-dropdown) and visibility conditions that select products, variants, or collections also require product read access. These requirements use the same access approval flow. Theme read access does not allow Forms to change theme files. See [Permissions](../core/tasks/permissions.md) for the full model.

A [Function that limits a discount to customer segments](../core/functions.md#limit-a-discount-to-customer-segments) needs `write_discounts` to publish the discount and `read_customers` to verify your selected segments.

<figure><img src="../.gitbook/assets/mechanic-permissions.png" alt="The Permissions section in Mechanic settings, showing required and available Shopify API scopes"><figcaption></figcaption></figure>

## Mechanic webhooks

Inbound HTTP webhooks that let any external system (a form builder, a CRM, an ERP, a fulfillment service) trigger your tasks. Each webhook gets a unique URL you can POST data to, and incoming requests become `user/...` events. Mechanic’s own [storefront forms](forms.md) connect to these same webhooks: choose one in the form’s Submission settings, then subscribe tasks to its topic. See [Mechanic webhooks](../platform/webhooks.md).

## Custom Shopify webhooks

Advanced Shopify-side filters and payload customization for supported Shopify webhook topics, routed onto a custom Mechanic event topic. Most tasks should use regular `shopify/...` subscriptions; reach for this when you want filtered deliveries, slim payloads, Shopify-side metafield filtering or delivery, or [metaobject webhooks](../platform/shopify/custom-webhooks.md#how-do-i-receive-shopify-metaobject-webhooks-in-mechanic) (which native subscriptions don't cover). See [Custom Shopify webhooks](../platform/shopify/custom-webhooks.md).

If you're not sure which path you want: most data coming from Shopify should use a regular `shopify/...` task subscription. Use Custom Shopify webhooks only when Shopify should filter or reshape the delivery before Mechanic receives it. Data coming from anywhere else should use Mechanic webhooks.

## ShopifyQL events

Choose **New ShopifyQL event** to trigger tasks with Shopify Analytics. For example, send an event when today’s sales reach $5,000. Open a saved event to see its last reading, when checks resume, and which tasks subscribe to it.

You can also [add a subscription](../core/tasks/subscriptions.md#add-a-subscription) from a task. Choose **ShopifyQL events** to reuse an event or create one. [Set up a daily sales goal](../platform/events/shopifyql.md).

## Event filters

Advanced. Liquid code that runs before tasks to decide whether an event should be processed — for example, skipping test orders or pausing processing during maintenance. See [Event filters](../platform/events/filters.md).

## Email

* **Default outbound email** — the auto-assigned email address Mechanic uses for sending, with email verification status
* **Custom outbound email** — use your own domain, verified via DNS records. See [Custom email addresses](../platform/email/custom-email-domain.md).

## Email templates

Optional. Reusable HTML [email templates](../platform/email/templates.md) for use in tasks. Templates support Liquid variables.

## Cache endpoints

Only needed if external apps need to read data from your tasks. Create URLs that return [cached](../platform/cache/) task data as JSON — useful for dashboards or integrations that need to pull information from Mechanic.

## Globals and secrets

Reusable shop-level values for tasks. Globals are visible JSON values that can be shared with task repos and the CLI. Secrets are write-only string values for credentials, tokens, signing keys, and other sensitive data.

Tasks can read globals with `globals.some_key` and reference secrets with `secrets.some_key`. Task options can also render dropdowns for selecting existing globals or secrets. See [Globals and secrets](../platform/globals-and-secrets.md).

<figure><img src="../.gitbook/assets/mechanic-globals-secrets-settings.png" alt="The Globals and secrets section in Mechanic settings, showing one global and one secret"><figcaption></figcaption></figure>

## API tokens

Tokens let the [Mechanic CLI](../platform/mechanic-cli.md), scripts, and other tools work with this shop. A token can read, preview, and publish tasks and manage shop globals and secrets. It can also read, check, and save Function drafts. If publication via API is enabled separately for the shop, any of its active tokens can submit a saved rule for publication. Mechanic only shows a token once, when it is created; if a token is lost or exposed, revoke it and create a new one.

Use a separate token for each device, repository, or automation. Each shop can have up to five active API tokens; revoke unused tokens before creating more.

<figure><img src="../.gitbook/assets/mechanic-api-tokens-settings.png" alt="The API tokens section in Mechanic settings, showing one active API token"><figcaption></figcaption></figure>

See [API tokens and task sync API](../platform/mechanic-task-sync-api.md) for token safety and automation details.

## Authentication

Only needed if your tasks use Google Sheets, Airtable, or Slack integrations. Connect your accounts here so tasks can interact with those services. Credentials are encrypted and stored securely. See [Integrations](../platform/integrations/).
