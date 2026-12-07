# Customer account and order information

Show customers an update on their account or order page, with an optional link or question form. A Mechanic task can maintain the message in a Shopify metafield.

For example, show “Your customization proof is ready” on an order and let the customer ask for a change.

## Create the block

In **Forms**, choose **Customer accounts** or **Order status**. In **Content**, choose **Information, with an optional action**.

In **Message**, add a heading, then write a message or use a customer/order text metafield. The selected metafield appears as a short summary, such as **Order metafield: custom.mechanic_customer_update**. Choose **Change metafield** to edit the source, namespace, or key. These identify where the message is stored; they are not the message itself. Choose only information intended for that customer to read. Customer account pages read the signed-in customer; order pages can read that customer or the order they own. Single-line and multi-line text are supported. Empty or unsupported values hide the block.

In **Action**, choose **No action**, **Open a link**, or **Open this form**. For a form action, choose **Edit questions** to open the question builder, then **Done editing questions** to return to the compact view. These controls do not discard your questions. The **Customer preview** lets you try opening the form; metafield text in the preview is a sample, not live customer data. Links use a complete HTTPS URL. A form action opens the questions you configure and sends answers to its event topic. Enable a task subscribed to that topic; without one, the information still shows but its form button is hidden.

Use **Visibility** to choose who sees it, using customer tags or customer metafields; order blocks also support order metafields, fulfillment status, and order age. See [visibility conditions](account-and-order-forms.md#choose-when-it-appears). A visibility condition can use a different metafield from the displayed message. Publish, then follow **Placement** to add it in Shopify’s checkout and accounts editor. For a dedicated account page, add a customer menu link too. Publishing alone does not place it on your store.

## Starter: Order update and question

1. Choose the **Order update and question** template.
2. Add [Publish an order update for a customer](https://tasks.mechanic.dev/publish-an-order-update-for-a-customer). Keep its metafield and event topic matched to the template, enable the task, and approve its requested Shopify access.
3. Publish and place the block on the order page.
4. Run the task with a test order ID and the message to display. After its Shopify action succeeds, open or refresh that customer’s order page.
5. Submit a question. Find it in the task’s event log, then run the task again to publish a reply as the new message.

This starter stores one current update. Customer questions are recorded in Mechanic and do not replace the public message. It does not send email; another task can subscribe to the same topic to notify your team or connect to another service.

Tasks run in the background. Customers see updated information when they reload or reopen the page. A form confirmation means the request was received, not that a task has finished. This is not a live chat or a request-history interface.
