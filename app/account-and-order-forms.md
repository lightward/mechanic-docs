---
description: Let signed-in customers send account questions and order requests to your Mechanic tasks.
---

# Customer account and Order status forms

Add a form where customers manage their account or view an order. They can ask a question, request help with an order, or give you information your tasks need. Mechanic attaches verified customer identifiers—and order identifiers for an order form—then runs the tasks subscribed to its event topic.

**Customer submits a form → Mechanic creates an event → subscribed tasks run.**

Tasks can email your team, update Shopify, or call your ERP, CRM, or another API. A confirmation means the submission was received. It does not mean the task has finished, a request was approved, or an order was changed. Task results and custom validation errors do not return to the open form.

## Choose where the form belongs

| Surface | Placement | Context included with the answers |
| --- | --- | --- |
| Customer accounts | Profile page block, order-list page block, or a dedicated form page | Signed-in customer |
| Order status | A block on the Order status page, or an order action that opens a form | Signed-in customer and the selected order |

The order action can also appear on an order in the customer's order list. A general order-list **block** is account-scoped; it does not select an order.

These forms use Shopify's new customer accounts. They do not add fields to checkout or the Thank you page. Customers must sign in. For an order form, Mechanic checks that the selected order belongs to that customer.

## Build and connect a form

1. Open **Forms → Create form** and choose **Customer accounts** or **Order status**.
2. Start with **Ask a question** or **Ask about an order**, or create your own form. Edit its questions and confirmation message.
3. In **Submission settings**, choose an event topic such as `user/customer_account/request` or `user/order/request`. Use the same topic in your task's subscriptions. All enabled matching tasks may run; use separate topics for separate workflows.
4. Configure and enable the task. Approve any requested Shopify access and, if it sends email, [email access](../platform/email/README.md).
5. Save and publish the form. A customer can use it only while it is published and has an enabled task subscribed to its topic.

The starters create editable form drafts. They do not install tasks or decide how to handle the answers. Publishing makes the form available for placement; it does not automatically add it to your account pages.

Account and order forms support a single page with up to 50 fields: short and long text, email, phone, number, date, dropdown, checkbox, and heading. Conditional questions are supported. File uploads, customer prefill, cart saving, and storefront visibility rules are not included.

## Add it to customer accounts

Open the form's placement tab and copy its **Form ID**. In Shopify's checkout and accounts editor, add the matching Mechanic extension and paste the ID into its **Form ID** setting:

- **Customer accounts:** add **Mechanic account form** to the profile or order-list page, or add **Mechanic account form page** and a navigation link to it.
- **Order status:** add **Mechanic order form** to the Order status page, or to the order actions menu to open the form. Set **Order action label** to the name customers should see.

Save your changes in Shopify. Each placement selects one form. Use the same Mechanic app where you created it, especially if you also have a staging app installed. The dedicated page displays the selected form; it is not a request-history page.

Mechanic requests customer access for these forms and order access for order forms. Shopify normally limits order access to the last 60 days. If you need forms on older orders, enable Mechanic's existing **Read all orders** setting and approve its access.

## Use the event in a task

The event topic is the one you configured. Its source is `customer_account` or `order_status`.

| Event value | Meaning |
| --- | --- |
| `event.data.answers` | Submitted answers, keyed by each field's **Field key** |
| `event.data.customer.id` | Verified customer ID |
| `event.data.customer.admin_graphql_api_id` | Customer GraphQL ID |
| `event.data.order.id` | Verified order ID, on Order status submissions only |
| `event.data.order.admin_graphql_api_id` | Order GraphQL ID, on Order status submissions only |
| `event.data.form.id` | The submitted form |
| `event.data.form.revision` | Its published version |
| `event.data.form.surface` | `customer_account` or `order_status` |

The event includes identifiers, not a full customer or order record. Tasks can query the fields they need through GraphQL. Answers reflect the submission; details queried by a task reflect the time that task runs. Keep field keys stable once your task uses them.

Submissions follow Mechanic's [event retention policy](../platform/policies/data.md#retention-of-events). Use a task to save a lasting record if needed. Retrying the same submission reuses its retained event; this does not prevent duplicate emails from manually rerunning an event or installing multiple matching tasks.

## Test the complete workflow

- Sign in as a test customer, open the form in each placement you use, and submit an identifiable note.
- Check the event in Mechanic: answers, customer ID, and—if applicable—order ID. Inspect the task run and confirm the intended result separately.
- Open an order-status link while signed out and check the sign-in flow.
- Unpublish the form or disable its only subscribed task and confirm customers cannot send new submissions.

If a form is unavailable, check its Form ID, published version, enabled task subscription, and Shopify access. A missing or inaccessible order is not exposed to another customer. Changing the draft does not update the customer-facing version until you publish again.

Unpublishing stops new submissions. It does not undo events or task actions already accepted. Disable tasks separately if you want to stop their future processing.
