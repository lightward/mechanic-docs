---
description: Let signed-in customers send account questions and order requests to your Mechanic tasks.
---

# Customer account and Order status forms

Let signed-in customers ask a question from their account or request help with a specific order. Mechanic includes the verified customer ID with each submission and the order ID when the customer is asking about an order. Customers can skip typing those details.

**Customer submits a form → Mechanic creates an event → subscribed tasks run.**

For example, a customer opens **Ask about an order** and asks to change the delivery address. The [order request task](https://tasks.mechanic.dev/email-your-team-a-customer-order-request) emails your team the question and a link to the order. Your team can check the order and reply by email. The address stays the same until someone or a task changes it.

## What customers see after submitting

The customer sees your confirmation message. Tasks run in the background. Use wording that confirms receipt, such as “Thanks, we received your request.” The form cannot display a task result or a custom validation error from a task.

Reopening the form starts a new request. Customers won't see their earlier questions or your replies on the page. If you want to keep a record, have a task send the answers to your support system or CRM.

## Choose where the form belongs

| Surface | Placement | Context included with the answers |
| --- | --- | --- |
| Customer accounts | Profile page block, order-list page block, or a dedicated form page | Signed-in customer |
| Order status | A block on the Order status page, or an order action that opens a form | Signed-in customer and the selected order |

The order action can also appear on an order in the customer's order list. A general order-list **block** is account-scoped; it does not select an order.

These forms use Shopify's new customer accounts. They do not add fields to checkout or the Thank you page. Customers must sign in. For an order form, Mechanic checks that the selected order belongs to that customer.

## Build and connect a form

Open **Forms → Create form** and choose **Customer accounts** or **Order status**. Choose a starter or start from scratch. Each starter creates an editable draft. You can use one of these two tasks to email your team.

| Starter | Default event topic | Matching task |
| --- | --- | --- |
| Ask a question | `user/customer_account/request` | [Account request](https://tasks.mechanic.dev/email-your-team-a-customer-account-request) |
| Request a business account | `user/customer_account/business_request` | [Account request](https://tasks.mechanic.dev/email-your-team-a-customer-account-request) |
| Ask about an order | `user/order/request` | [Order request](https://tasks.mechanic.dev/email-your-team-a-customer-order-request) |
| Report an order problem | `user/order/problem` | [Order request](https://tasks.mechanic.dev/email-your-team-a-customer-order-request) |

1. In **Build form**, edit the questions and confirmation message.
2. In **Submission settings**, copy the **Event topic** and open the matching task. You can also use a custom task.
3. Set the email task’s **Event topic** to the one you copied. Choose your team’s inboxes, enable the task and approve any requested Shopify and [email access](../platform/email/README.md).
4. Return to **Submission settings** and choose **Refresh tasks**. Check that the task appears and is enabled.
5. Save and publish the form, then follow [the placement instructions](#add-it-to-customer-accounts). Publishing alone doesn’t add the form to Shopify.

Every enabled task subscribed to the topic can run. If you use both starters for the same location, give each topic its own copy of the email task. You can also share a topic if you want the same tasks to handle both forms.

## Reply to a request

The email tasks notify the inboxes you choose. To answer the customer, choose **Reply** on the notification. Check the recipient and remove any quoted internal details before sending.

- **If the customer has an email on their Shopify profile**, your reply goes there, even if they entered a different address on the form.
- **If the profile has no email**, the notification says so. Replies go to your shop’s contact address. Check the customer’s Shopify profile for another way to reach them.

If you installed an earlier version of either task, review the library update before testing replies. Custom tasks control their own email behavior.

## Supported fields

Use up to 50 fields on a single page. You can add short or long text, email, phone, number, date, dropdown, checkbox and heading fields. You can also show questions based on earlier answers.

For a dropdown, enter the choices yourself. [Shopify collection dropdowns](forms.md#use-a-shopify-collection-in-a-dropdown), live estimates, custom answer validation and confirmation links are available on storefront forms only. Account and order forms don't support file uploads, customer prefill or cart saving.

## Choose when it appears

Use the **Visibility** tab to show a form only when **all** or **any** of your conditions match:

- **Customer tag:** has or does not have a tag, on either surface. Tags match without regard to capitalization.
- **Customer metafield:** text, true/false, or empty/not-empty conditions on the signed-in customer. Available on either surface.
- **Order metafield:** the same conditions on the selected order, on order forms.
- **Order fulfillment status:** is or is not a selected status, on order forms. Partially fulfilled and fulfilled are separate statuses.
- **Order age in days:** less than or at least a number of days since the order was created. A day means 24 hours.

For example, show an order-help form only for fulfilled orders created less than 30 days ago. With no conditions, forms are available to all signed-in customers with access to that page. You can also turn off **Show form to customers** to hide all placements. Save and publish to apply changes.

For a metafield condition, enter the **namespace** and **key** from Shopify’s custom data settings. Choose **Text equals**, **Text does not equal**, **Is true**, **Is false**, **Is empty**, or **Is not empty**. For example, show an account request only when the customer's `custom.approved` metafield **Is true**.

Use single-line text, multi-line text, or true/false metafields. Text comparisons are exact, including capitalization and spaces. Missing fields and blank text match **Is empty**; they do not match **Text does not equal** or **Is false**. A false boolean is still **not empty**. Numbers, dates, lists, JSON, and reference fields are not supported. A field that cannot be read or has an unsupported type does not match any condition.

Visibility metafields control whether the form appears; their values are not displayed to customers or included in the submission event.

Mechanic checks the conditions when the form loads and again when it is submitted. Nonmatching blocks and order menu actions are hidden; an already-open action or dedicated page explains that the form is unavailable. Tasks should still check current eligibility before taking action.

## Add it to customer accounts

Open the form’s **Placement** tab and copy its **Form ID**. In Shopify's checkout and accounts editor, add the matching Mechanic extension and paste the ID into its **Form ID** setting:

- **Customer accounts:** add **Mechanic account form** to the profile or order-list page, or add **Mechanic account form page** and a navigation link to it.
- **Order status:** add **Mechanic order form** to the Order status page, or to the order actions menu to open the form. Set **Order action label** to the name customers should see.

For a dedicated account page, use **Add to menu** in the editor and give the navigation link a clear name, such as **Ask a question**. Creating the page alone does not put it in the customer menu.

Save your changes in Shopify. Each placement selects one form. Use the same Mechanic app where you created it, especially if you also have a staging app installed. The dedicated page displays the selected form; it is not a request-history page. Visibility rules can make that form unavailable, but do not remove its navigation link from the customer menu.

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

- Sign in as a test customer, find the form through each page or menu you configured, and submit an identifiable note.
- Check the event in Mechanic: answers, customer ID, and—if applicable—order ID. Inspect the task run and confirm the intended result separately.
- If you use an email starter, choose **Reply** on the notification and verify the recipient before sending. Reopen the form and check that it is ready for another request.
- Open an order-status link while signed out and check the sign-in flow.
- Unpublish the form or disable its only subscribed task and confirm customers cannot send new submissions.

If a form is unavailable, check its Form ID, published version, enabled task subscription, Visibility settings, and Shopify access. A missing or inaccessible order is not exposed to another customer. Changing the draft does not update the customer-facing version until you publish again.

Unpublishing stops new submissions. It does not undo events or task actions already accepted. Disable tasks separately if you want to stop their future processing.
