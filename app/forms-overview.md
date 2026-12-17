---
description: Build forms for your online store, Shopify POS, and customer account pages, and connect the answers to your Mechanic tasks.
---

# Forms

Mechanic Forms lets you build questions visually and collect answers where customers and staff use Shopify. Your tasks decide what happens next: email your team, update Shopify, or send information to another service.

Open **Forms → Create form** in Mechanic and choose where the form will be used.

## Choose where to use your form

| Guide | Where it appears | Examples |
| --- | --- | --- |
| [Storefront forms](forms.md) | Your online store's theme | Quote requests, wholesale applications, gift messages |
| [POS forms](pos-forms.md) | Shopify POS | Engraving instructions, gift notes, customer follow-up requests |
| [Customer account and Order status forms](account-and-order-forms.md) | Shopify's new customer account pages and Order status page | Account questions, requests about a specific order |

To let customers pick a product or variant from your Shopify catalog, use a [collection dropdown](forms.md#use-a-shopify-collection-in-a-dropdown) in a storefront form. The [sample request walkthrough](forms.md#collect-a-sample-request) shows how to display a subtotal as the shopper changes the quantity.

Each surface has its own placement options and supported fields. Choose a starter or build from scratch, then follow the guide for that surface to connect and place the form.

To show a message with an optional link or question on an account or order page, see [Customer account and order information](account-information.md).

## Decide what happens with the answers

**Send a request to tasks.** Submitting a form creates a Mechanic event. Enabled tasks subscribed to its topic can process the answers and use Shopify or other APIs. Tasks run in the background: the form's confirmation means the request was received, not that a task has finished. Tasks cannot return processing results or custom validation errors to the open form.

**Save details with a purchase.** Storefront and POS forms can save answers with the cart; POS forms can also save answers with an individual item. The details carry onto the order at checkout, where tasks can use them when the order is created or fulfilled. Saving these answers does not itself trigger a task.

Starters give you editable questions. They do not automatically install a task or add a form to Shopify. The surface guides explain the remaining setup and include matching tasks where available.
