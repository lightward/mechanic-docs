---
description: Test a task with sample events and check which actions it would propose, including cases where it should do nothing.
---

# Defining preview events

A **preview event** gives your task a specific input. An **expected outcome** tells Mechanic which actions the task should propose for that input. You can try several examples for the same topic, change your Liquid, and see which outcomes changed. [Previews](./) never perform the proposed actions.

For example, a workshop needs an email when a paid order from Shopify POS includes engraving. What happens if the order came from the online store, or if it was cancelled? [Try the example](#check-what-your-task-would-do) to check all three cases.

## Configuration

1. Open a task in the [task editor](../../../app/task-editor.md) and choose **Edit code** if the tabs are hidden.
2. In **Code**, check the task’s [subscriptions](../subscriptions.md). Open **Preview events**.
3. Under **Create a preview event**, choose a topic to start from a sample, or choose **(blank)** to supply your own.
4. Give each case a description, topic and data. Choose an **Expected outcome** if you want Mechanic to check it.
5. Review **Expected outcomes** in the preview pane as you edit. Save the task to keep your examples and checks.

Mechanic uses your definitions for each matching topic. For subscribed topics without a definition, Mechanic [generates a sample](./#sources). A sample in the editor can contain real shop data. Replace it with made-up values before saving or sharing your examples.

### Properties

#### Description

Name the scenario so you can recognize it in the results, such as “Cancelled POS order”.

#### Topic

Use the [event topic](../../events/topics.md) the task subscribes to, such as `shopify/orders/paid`. Adding a preview event doesn’t subscribe the task to that topic.

#### Data

In **Data (JSON)**, paste only the payload that becomes `event.data`. For an order event, use the order fields directly. If your code reads only `order.email`, this is enough.

```json
{"email": "shopper@example.com"}
```

Defining an event lets Mechanic build the usual [subject variables](../code/environment-variables.md#event-subject-variables) for you. For example, you can read custom attributes on an [order](../../../platform/liquid/objects/shopify/order.md) using either `order.note_attributes.color` or `order.note_attributes[0].value`.

Keep the input intact when the task runs. If you assign a sample `order` whenever `event.preview` is true, you replace every case with the same order. Use [stub data](stub-data.md) for separate Shopify queries or lookups such as `customer.orders.first`, which can’t fetch live data during preview.

#### Expected outcome

| Choose | What Mechanic checks |
| --- | --- |
| **No expectations** | Show the preview without checking its actions. Use this to explore an example. |
| **No actions** | The task must run successfully and propose zero actions. Logs are fine. |
| **Specific actions** | List every action type and its exact count. Choose **Add another action type** if needed. An extra or missing action fails the check. |

Counts must be whole numbers greater than zero. Mechanic counts all the actions proposed across the task runs for that event, including runs from delayed subscriptions. The order of the actions doesn’t matter.

For **Email**, you can also enter a **Recipient** or **Subject**. Each field you fill in must match every proposed email exactly. For example, a single address in an array differs from that same address supplied as a string. The check examines the proposed email before delivery.

## Check what your task would do

Start a new task and use **Import** in the task editor to paste the complete **Task JSON** below. Keep the task disabled. You can preview the example without saving it. The **Liquid** tab shows the same script in a more readable form.

{% tabs %}
{% tab title="Task JSON" %}

```json
{
  "name": "Email the workshop for paid POS engraving orders",
  "subscriptions": ["shopify/orders/paid"],
  "subscriptions_template": "shopify/orders/paid",
  "options": {},
  "script": "{% if order.source_name == \"pos\" and order.cancelled_at == nil %}\n  {% for item in order.line_items %}\n    {% for property in item.properties %}\n      {% if property.name == \"Engraving\" and property.value != blank %}\n        {% action \"email\" %}\n          {\"to\":\"workshop@example.com\",\"subject\":\"Engraving\",\"body\":{{ property.value | json }}}\n        {% endaction %}\n        {% break %}\n      {% endif %}\n    {% endfor %}\n  {% endfor %}\n{% endif %}",
  "preview_event_definitions": [
    {
      "description": "Paid POS order with engraving",
      "event_attributes": {
        "topic": "shopify/orders/paid",
        "data": {
          "source_name": "pos",
          "cancelled_at": null,
          "line_items": [
            {"properties": [{"name": "Engraving", "value": "Private engraving"}]}
          ]
        }
      },
      "expected_actions": {
        "email": {"count": 1, "fields": {"to": "workshop@example.com"}}
      }
    },
    {
      "description": "Cancelled POS order",
      "event_attributes": {
        "topic": "shopify/orders/paid",
        "data": {
          "source_name": "pos",
          "cancelled_at": "2026-01-09T12:00:00Z",
          "line_items": [
            {"properties": [{"name": "Engraving", "value": "Private engraving"}]}
          ]
        }
      },
      "expected_actions": {}
    },
    {
      "description": "Paid online order",
      "event_attributes": {
        "topic": "shopify/orders/paid",
        "data": {
          "source_name": "web",
          "cancelled_at": null,
          "line_items": [
            {"properties": [{"name": "Engraving", "value": "Private engraving"}]}
          ]
        }
      },
      "expected_actions": {}
    }
  ]
}
```

{% endtab %}
{% tab title="Liquid" %}

The subscription is `shopify/orders/paid`. The script proposes one [email](../../actions/email.md) per engraved line item on an uncancelled POS order.

```liquid
{% if order.source_name == "pos" and order.cancelled_at == nil %}
  {% for item in order.line_items %}
    {% for property in item.properties %}
      {% if property.name == "Engraving" and property.value != blank %}
        {% action "email" %}
          {"to":"workshop@example.com","subject":"Engraving","body":{{ property.value | json }}}
        {% endaction %}
        {% break %}
      {% endif %}
    {% endfor %}
  {% endfor %}
{% endif %}
```

{% endtab %}
{% tab title="Expected outcomes" %}

| Preview event | Expected | Proposed | Result |
| --- | --- | --- | --- |
| Paid POS order with engraving | 1 email to `workshop@example.com` | 1 email | Passed |
| Cancelled POS order | No actions | No actions | Passed |
| Paid online order | No actions | No actions | Passed |

{% endtab %}
{% endtabs %}

Open **Preview events**. All three orders have the same engraving. The first checks one email and its recipient. The other two each change one fact and require **No actions**.

In **Code**, remove `and order.cancelled_at == nil` from the first line. Leave the examples alone. Only **Cancelled POS order** should now show **Mismatch**. The task proposed one email when it should have proposed none. Restore the condition and check that all three pass again.

### Reading the results

| Result | What to do |
| --- | --- |
| **Passed** | The proposals matched. Check that your examples cover all the branches you care about. |
| **Mismatch** | Compare the expected and proposed counts. If the counts match, check the email recipient and subject. |
| **Not run** | Check the topic and the task’s subscriptions. A skipped event can’t prove the task should do nothing. |
| **Run failed** | Review the task or action error in the preview pane, fix it and try again. |
| **Not checked** | Mechanic didn’t return a result for that check. [Retry the preview](./#when-a-preview-is-unavailable) before relying on it. |

You can still save a task with a mismatch. Review unexpected results before enabling the task. A passing preview checks the examples you supplied. It can’t confirm that an email will arrive.

### Example

If you’re following [Practicing writing tasks](../../../resources/tutorials/practicing-writing-tasks.md), try two events with topic `shopify/customers/create`. Use one address ending in `@gmail.com` and a second ending in `@example.com`. Expect the Shopify action your task uses to tag the first customer, and choose **No actions** for the second. Include any other fields your code needs, such as a sample customer ID.

## Versioning

Preview events and expectations are part of the task’s version history and [JSON export](../import-and-export.md). Keep descriptions, payloads and expected field values free of private information.

In a task file, each entry in `preview_event_definitions` can have an `expected_actions` key alongside `description` and `event_attributes`. Omit the key for **No expectations**, use `{}` for **No actions**, or specify exact counts and optional email fields as in the example. You can run the same checks with the [Mechanic CLI](../../../platform/mechanic-cli.md#preview-locally) or [task sync API](../../../platform/mechanic-task-sync-api.md#preview-and-publish-behavior).
