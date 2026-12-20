---
description: Receive data from external services and trigger Mechanic tasks via webhooks.
---

# Mechanic webhooks

A Mechanic **webhook** allows data to be submitted directly to Mechanic, resulting in a new [**event**](../core/events/) having a particular topic, containing the submitted data. Webhooks are called with simple HTTP POST requests, which means they can be called from any programming language, and from many applications. This makes Mechanic an integration endpoint for your Shopify stack — any system that can make an HTTP POST (an ERP, a CRM, a fulfillment service, a form builder) can trigger Mechanic tasks and pass along data. Combined with the [HTTP action](../core/actions/http.md) for outbound requests, this gives you bidirectional integration with any API-accessible service.

Mechanic's webhook API includes CORS support for all origins, making these requests available for use in online user experiences. For securing webhooks against unauthorized access, see [Securing Mechanic webhooks](../techniques/securing-mechanic-webhooks.md).

{% hint style="info" %}
This article is an introduction to webhooks. To get started quickly, see [Creating a Mechanic webhook](../resources/tutorials/creating-a-mechanic-webhook.md).
{% endhint %}

{% hint style="info" %}
Tools like [Postman](https://www.postman.com/) ([docs](https://learning.postman.com/docs/sending-requests/requests/)) can be useful for exercising Mechanic webhooks without code, for verifying their behavior.
{% endhint %}

## Looking for custom Shopify webhooks?

Two different features in Mechanic share the word "webhooks" — make sure you're on the right page.

* **This page (Mechanic webhooks)** — inbound HTTP from any system. Any service that can POST to a URL (a form builder, an ERP, a CRM, a fulfillment service) can trigger Mechanic tasks via these. Creates `user/...` events.
* **[Custom Shopify webhooks](shopify/custom-webhooks.md)** — Shopify-side filtering and payload customization for Shopify's own webhook deliveries. Trim payloads with `include_fields`, filter at Shopify (e.g. only `status:active` products), receive metafields and metaobject events. Also creates `user/...` events.

Quick decision: data coming from Shopify? Start with a regular `shopify/...` task subscription. Use [Custom Shopify webhooks](shopify/custom-webhooks.md) only when Shopify needs to filter or reshape the delivery first. Data coming from anywhere else? Stay here.

## Storefront form submissions

[Storefront forms](../app/forms.md) let you build customer-facing forms visually in Mechanic and place them in your theme. In Submission settings, select an ordinary Mechanic webhook. The storefront posts to that webhook URL, and its event topic determines which subscribed tasks receive the answers. Forms uses the same webhook ingress and event processing as any other sender.

For task authors, answers appear under `event.data.fields` in Auto mode, or `event.data.body.fields` in Full request mode. Each answer uses the field's data key. Keep those keys stable once tasks depend on them; labels can change independently.

These are multipart form submissions:

* Scalar answers are strings, including numbers and checkbox values (`"true"` or `"false"`).
* Checkbox groups are arrays; empty groups and unselected files are omitted. Hidden conditional fields are omitted too.
* Address fields contain their component values in a nested hash.
* Uploaded files use the [standard webhook file format](#file-uploads). The Forms builder limits files to **3 MB total per submission**.
* `form.id` identifies the form, `form.revision` identifies its published version, and `submission_id` identifies the browser's submission attempt. In Full request mode, these are under `event.data.body` along with the answers.

Treat all submitted data as visitor input and validate what your task needs. [Form visibility](../app/forms.md#choose-when-a-form-appears) determines whether the theme shows a form; it does not authenticate requests to its public webhook. A submitted email address or identifier does not establish the visitor's identity. The browser's submission ID is useful for correlation; it does not make webhook delivery or task actions run exactly once.

The form's confirmation acknowledges receipt, not completed task actions. See [Responses](#responses) for how queued processing works, and the [Forms guide](../app/forms.md#put-submissions-to-work) for email, Google Sheets/Drive, and Shopify metaobject tasks.

### Product and variant answers

A [collection dropdown](../app/forms.md#use-a-shopify-collection-in-a-dropdown) sends one Shopify global ID as a string under the field’s key. **Product first, then variant** and **All variants in one list** send the selected variant ID, even when the form chooses the only variant automatically. **Products only** sends a product ID such as `gid://shopify/Product/123`. The form omits the intermediate product choice, display labels, prices, and calculated headings.

For example, a customer chooses **2 samples** on the **Sample request** starter. Here is the resulting `event.data.fields` in Auto mode, or `event.data.body.fields` in Full request mode.

```json
{
  "variant_id": "gid://shopify/ProductVariant/456",
  "quantity": "two",
  "email": "customer@example.com"
}
```

To read the selected variant in your task, use the snippet for your webhook’s event data mode. If your dropdown has a different key, replace the last `variant_id` with that key.

**Auto**

```liquid
{% assign variant_id = event.data.fields.variant_id %}
```

**Full request**

```liquid
{% assign variant_id = event.data.body.fields.variant_id %}
```

For the example above, either snippet in its matching mode gives `gid://shopify/ProductVariant/456`.

The starter uses a multiple-choice field with the values `one` and `two`. Map only those values to quantities 1 and 2. If you replace that question with a Number field, check for a positive whole number within the limits you allow. **Availability inquiry** also uses `variant_id` and can include a sold-out variant. **Product registration** uses `product_id`.

Anyone can bypass form validation by posting directly to the webhook. Before creating a draft order from a selection, have your task check the ID type, collection membership, availability, quantity, and any other restrictions. Let Shopify price the variant for the intended buyer. The [cart quote task](../app/forms.md#example-request-a-quote-from-the-cart) builds its lines from the cart. To build lines from dropdown answers, use a custom task.

### Cart contents and customer context

With **Include the cart with each submission** enabled, the multipart body also contains `cart` as a JSON string and `customer_context` as a signed string. In Auto mode, read `event.data.cart`; in Full request mode, read `event.data.body.cart`. Parse the cart with `parse_json`. It contains up to 100 lines and 64 KB, including product/variant IDs, quantities, properties, and subscription/bundle indicators. Prices, discounts, and the private cart token are omitted.

Cart contents and answers remain visitor input. To link a Shopify customer, use [`event.storefront_form_customer`](liquid/objects/event.md#storefront-form-customer) rather than trusting an entered email or customer ID. This helper verifies the context only when your task reads it. The submission is still an ordinary webhook event; other subscribed tasks are unaffected.

The [cart quote walkthrough](../app/forms.md#example-request-a-quote-from-the-cart) uses the **Create a draft order from a storefront form** task, which validates the cart and lets Shopify supply prices.

## Look up a webhook by topic

When reviewing a task subscription, use `mechanic webhooks list` to see which enabled webhooks can produce its event topic. For the command and its JSON output, see [Find incoming webhook topics](mechanic-cli.md#find-incoming-webhook-topics).

## Configuration

In the task editor, choose **Add subscription** → **Mechanic webhooks**. Pick an existing webhook to subscribe to its topic, or click **New** to create one. Choose an unused topic, click **Add to task**, then save the task. Find the new URL under **Settings** → **Mechanic webhooks**. Share it only with the service that should send data to Mechanic.

If the topic is already in use, check which webhook sends to it. Choose **Use existing topic** to receive those deliveries. If you need a separate URL and separate deliveries, enter a different topic.

![The task editor offers to use an existing warehouse webhook topic when a second webhook asks for the same name](../.gitbook/assets/task-subscriptions-new-webhook.jpg)

You can also create and manage webhooks directly in **Settings** → **Mechanic webhooks**.

<figure><img src="../.gitbook/assets/mechanic-webhooks.png" alt="The Mechanic webhooks section in Settings, showing webhook name, event topic, event data mode, and webhook URL fields"><figcaption></figcaption></figure>

* Name — Something to remember this webhook by ✨
* Event topic — The [topic](../core/events/topics.md) used for events created via this webhook
* Event data mode — Either "Auto" or "Full request"; see below
* Webhook URL — A unique, permanent, webhook-specific URL, supplied by Mechanic after creating the webhook

### Event data mode

Each webhook has a choice of modes used to translate request data into event data.

{% hint style="info" %}
Changing a webhook's event data mode takes effect immediately for all incoming requests. It does not apply retroactively, i.e. it has no impact on webhook events that were received prior to the change.
{% endhint %}

#### Auto (default)

In "Auto" mode, event data is the result of merging an interpreted hash of parameters from the request body with an interpreted hash of parameters from the request query string.

If no parameters from the request body are found, or if parsing the request body fails for any reason, event data is set to parameters from the request query string.

If no structured parameters are found from either the request body or the request query string, event data is set to the request body in string form. If the string is blank (i.e. zero-length or consisting only of whitespace), event data is set to `null`.

#### Full request

In "Full request" mode, event data is set to a hash with the following keys:

<table><thead><tr><th width="171.33333333333331">Key</th><th width="213">Type</th><th>Notes</th></tr></thead><tbody><tr><td><code>body_base64</code></td><td>Base64-encoded string</td><td>The raw request body, encoded in base64</td></tr><tr><td><code>body</code></td><td>Hash, string, or null</td><td>The interpreted set of structured parameters from the request body; if no structured parameters are found, the raw request body as a string; or null if the body is empty or parsing fails for any reason</td></tr><tr><td><code>client_ip</code></td><td>String</td><td>The IP address of the requesting client</td></tr><tr><td><code>headers</code></td><td>Hash</td><td>Represents the request headers, keyed by lowercased header names, containing arrays of string values (⚠️ see warning below)</td></tr><tr><td><code>mime_type</code></td><td>String or null</td><td>The MIME type of the request as interpreted from the <code>content-type</code> request header, or null if that header was not found</td></tr><tr><td><code>query_string</code></td><td>String or null</td><td>Contains everything after the "?" character in the request URL, or null if no such value was found</td></tr><tr><td><code>query</code></td><td>Hash or null</td><td>Contains the interpreted set of structured parameters from the query string, or null if none were found</td></tr><tr><td><code>request_id</code></td><td>UUID string</td><td>Uniquely identifies the request, having the same value found in the original webhook request response in the <code>x-request-id</code> header</td></tr><tr><td><code>webhook_id</code></td><td>UUID string</td><td>Identifies the Mechanic webhook which handled the request</td></tr></tbody></table>

{% hint style="info" %}
Decode the base64-encoded request body with Liquid, using Mechanic's \[decode\\\_base64]\(liquid/filters/#base64-decode\_base64) filter.

```liquid
{% assign raw_request_body = event.data.body_base64 | decode_base64 %}
```
{% endhint %}

{% hint style="danger" %}
Mechanic's webhook request header representation has an important limitation: the array of values for each header is currently limited to a size of one (1). If multiple request headers are given using the same header name, their values will be concatenated with commas and represented in a single string, as the sole array element.

This means that a request which defines both `X-Foo: Bar` and `X-Foo: Baz` headers will be represented thusly:

```json
{
  "headers": {
    "x-foo": [
      "Bar,Baz"
    ]
  }
}
```

Let us first acknowledge that this is ridiculous. 💯 ✅

As of this writing (2023-03-08), an upstream provider of Mechanic's does not have proper support for requests containing repeated header names. Mechanic's behavior here is a compromise chosen (1) to allow us to resolve this in the future without requiring a change to the format of this representation, and (2) for consistency with [HTTP action's response format](../core/actions/http.md#response-headers).

When this issue is resolved, the header example above will be represented as follows:

```json
{
  "headers": {
    "x-foo": [
      "Bar",
      "Baz"
    ]
  }
}
```

Task code that reads webhook request headers should take these two possible representations into account.
{% endhint %}

{% code title="Sample " %}

```json
{
  "body_base64": "LS0tLS0[...]S0NCg==",
  "body": {
    "file_upload": {
      "content_base64": "iVBORw0[...]K5CYII=",
      "mime_type": "image/png",
      "name": "tiny.png",
      "size": 1265
    },
    "key": "value",
    "hash": {
      "key": "hash_value"
    },
    "array": [
      "array_value"
    ]
  },
  "client_ip": "8.8.8.8",
  "headers": {
    "content-length": [
      "1759"
    ],
    "content-type": [
      "multipart/form-data; boundary=----WebKitFormBoundaryqcjvhXaEdqng2TkC"
    ],
    "x-custom": [
      "Value"
    ],
    "x-foo": [
      "Bar,Baz"
    ]
  },
  "mime_type": "multipart/form-data",
  "query_string": "key=value&hash[key]=hash_value&array[]=array_value",
  "query": {
    "key": "value",
    "hash": {
      "key": "hash_value"
    },
    "array": [
      "array_value"
    ]
  },
  "request_id": "a8723f25-20ff-4b89-a46c-73fc387a16d3",
  "webhook_id": "d166806f-1f79-4283-b4b4-80a38ee04431"
}
```

{% endcode %}

## Requests

The Mechanic webhook API only accepts POST requests. (All other methods will receive a 405 Method Not Allowed response.)

Mechanic's webhook API includes CORS support for all origins, making these requests available for use in online user experiences.

### File uploads

File uploads are supported via multipart/form-data webhook requests. Each uploaded file will be represented in event data (regardless of event data mode) as a structured hash having the following keys:

* `content_base64` — A base64 string representation of the file content
* `mime_type` — The MIME type of the file, as declared in the headers for that file
* `name` — The original name of the file, as declared in the headers for that file
* `size` — An integer reflecting the size of the file in bytes

{% hint style="info" %}
Decode base64-encoded file content with Liquid, using Mechanic's \[decode\\\_base64]\(liquid/filters/#base64-decode\_base64) filter.

```liquid
{% assign file = event.data.body.my_upload %}
{% assign raw_file_content = file.content_base64 | decode_base64 %}
```
{% endhint %}

{% code title="File upload sample representation" %}

```json
{
  "my_upload": {
    "content_base64": "PD94bWw[...]mc+Cg==",
    "mime_type": "image/svg+xml",
    "name": "logo.svg",
    "size": 12345
  }
}
```

{% endcode %}

### Client-specific endpoints

When configuring an integration with external apps and services, some require specific behavior from webhook hosts – usually for the purposes of validating a webhook before it's enabled. Mechanic includes specific support for some known webhook clients. To request another, [share your request](https://mechanic.dev/feedback/?type=feature-request) with the service name and a link to its webhook documentation.

A webhook invocation signals its client selection via a path suffix. Given a webhook URL of `webhooks.mechanic.dev/0000..0000`, a client-specific endpoint for Ship24 (for example) would be available at `webhooks.mechanic.dev/0000..0000/ship24`.

| Client    | Webhook suffix | Behavior notes                                                                            |                                                                                                       |
| --------- | -------------- | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Asana     | asana          | Supports the `X-Hook-Secret` header for the handshake phase                               | [Docs](https://developers.asana.com/docs/webhooks)                                                    |
| Mailchimp | mailchimp      | Supports GET and POST requests; returns 200 OK response instead of 204 No Content         | [Docs](https://mailchimp.com/developer/transactional/docs/webhooks/)                                  |
| Ship24    | ship24         | Supports HEAD requests for webhook verification                                           | [Docs](https://documenter.getpostman.com/view/14877026/Tz5s4Gtu#3c5245aa-a14e-4995-ba3a-9045b92524e3) |

### Examples

With cURL:

```
curl -X POST -F foo=bar https://webhooks.mechanic.dev/abcdef12-3456-abcd-ef12-3456abcdef12
```

```
curl -X POST -H "content-type: application/json" -d @data.json https://webhooks.mechanic.dev/abcdef12-3456-abcd-ef12-3456abcdef12
```

With fetch:

```javascript
const data = {
  some_data: 'yep here it is',
};

fetch(
  'https://webhooks.mechanic.dev/0000-0000',
  {
    method: 'post',
    body: JSON.stringify(data),
    headers: {
      'content-type': 'application/json'
    },
  }
).then(console.log);
```

With jQuery:

```javascript
$.post('https://webhooks.mechanic.dev/0000-0000', { foo: 'bar' });
```

```javascript
$.ajax({
  url: 'https://webhooks.mechanic.dev/0000-0000',
  method: 'POST',
  data: { foo: 'bar' }
});
```

```javascript
let data = { foo: 'bar' };

$.ajax({
  url: 'https://webhooks.mechanic.dev/0000-0000',
  method: 'POST',
  headers: {
    'content-type': 'application/json'
  },
  data: JSON.stringify(data)
});
```

## Responses

A properly-formatted webhook request will always receive a 204 No Content response, even in the case of an incorrect webhook ID in the URL.

If an active webhook ID was used, then an event will be created with the submitted data. The event will be run asynchronously, along with any generated task and action runs that follow.

### Webhook request ID

All POST requests to webhooks.mechanic.dev will receive an `x-request-id` response header, containing a UUID. This ID can be used as a search term when looking up a Mechanic event, and can be referenced in Liquid as a part of the [Event object](liquid/objects/event.md) via `event.webhook_request_id`.

### Retrieving run results

The webhook ingress API is solely for ingesting data to form a new event. Because of this, the webhook response necessarily does not contain any data resulting from the runs that might follow. (To further explain the point: there could be zero task runs that follow, or many, and there are no hard guarantees for when those runs would finish.)

This means that the caller must use another avenue for retrieving the results of any generated runs. In general, there are three options for this:

* For a consistently re-occurring call with a single caller, the task responding to the webhook event may write its results to the [Mechanic cache](cache/), allowing the caller to retrieve results using a [cache endpoint](cache/endpoints.md).
* For calls with variable or multiple callers, use the webhook request ID by reading the `x-request-id` response header in your client code, and by referencing `event.webhook_request_id` in your task's Liquid code in. Tasks responding to the webhook event should store their results keyed by that UUID, using an external storage mechanism (possibly via the [HTTP](../core/actions/http.md) or [FTP](../core/actions/ftp.md) actions).
* For calls triggered by customer activity on an online Shopify storefront, consider (a) requiring the customer to be logged in, (b) sending the customer ID in the webhook request data, (c) storing task results in a customer metafield (using the [Shopify](../core/actions/shopify.md) action), and (d) using storefront Liquid to render the content of that metafield, polling until a value is present.
