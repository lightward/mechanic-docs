# Customer account and order information

Show customers an update on their account or order page, with an optional link or question form. A Mechanic task can maintain the message in a Shopify metafield.

For example, show “Your customization proof is ready” on an order and let the customer ask for a change.

## Create the block

In **Forms**, choose **Customer accounts** or **Order status**. In **Content**, choose **Information, with an optional action**.

In **Message**, add a heading, then write a message or use a customer/order text metafield. The selected metafield appears as a short summary, such as **Order metafield: custom.mechanic_customer_update**. Choose **Change metafield** to edit the source, namespace, or key. These identify where the message is stored; they are not the message itself. Choose only information intended for that customer to read. Customer account pages read the signed-in customer; order pages can read that customer or the order they own. Single-line and multi-line text are supported. Empty or unsupported values hide the block.

In **Action**, choose **No action**, **Open a link**, or **Open this form**. For a form action, choose **Edit questions** to open the question builder, then **Done editing questions** to return to the compact view. These controls do not discard your questions. The **Customer preview** lets you try opening the form; metafield text in the preview is a sample, not live customer data. Links use a complete HTTPS URL. A form action opens the questions you configure and sends answers to its event topic. Enable a task subscribed to that topic; without one, the information still shows but its form button is hidden.

Use **Visibility** to choose who sees it, using customer tags or customer metafields; order blocks also support order metafields, fulfillment status, and order age. See [visibility conditions](account-and-order-forms.md#choose-when-it-appears). A visibility condition can use a different metafield from the displayed message. Publish, then follow **Placement** to add it in Shopify’s checkout and accounts editor. For a dedicated account page, add a customer menu link too. Publishing alone does not place it on your store.

## Update a block from a task or integration

An information block displays the text stored in the customer or order metafield you select. Any Mechanic task that writes that metafield can update the block. For example, an ERP event could publish a production update, an approval task could display the next step, or an incoming email could provide a revised message. Another app or integration can write the same metafield too.

The block reads the saved text when the customer loads the page. There is no separate “send to block” action, and a running task does not return its result directly to an open form. Store only information intended for that customer to see. Visibility and order ownership checks still apply.

## Starter: Order update and question

This starter connects a customer’s question to your inbox. Reply to the email to replace the message on their order page.

1. Choose the **Order update and question** template.
2. Add [Publish an order update for a customer](https://tasks.mechanic.dev/publish-an-order-update-for-a-customer). Set **Team email** to the address that will receive questions and send replies. Keep the metafield and event topic matched to the template, enable the task, and approve its requested Shopify access. Your shop also needs [email approval](../platform/email/README.md).
3. Publish and place the block on the order page.
4. Run the task with a test order ID and an initial message. After its Shopify action succeeds, open or refresh that customer’s order page.
5. Submit a question. Reply to the email from your configured team address, keeping the subject unchanged. Write only the customer-facing answer above the quoted email and remove your signature.
6. Mechanic emails you after the update is saved. Reload the order page to see your answer replace the previous message.

Each question email accepts one reply within seven days. If the order-page message has changed since the question was sent, the task will not overwrite the newer update. If the email provider cannot extract your reply, the task leaves the page unchanged and emails your team. See the task’s instructions for details and troubleshooting.

This starter stores one current update, not a conversation history. Questions do not replace the displayed message, and the starter does not send the customer an email. You can still publish an update using **Run task**, or have another task maintain the same metafield.

Tasks run in the background. Customers see updated information when they reload or reopen the page. A form confirmation means the request was received, not that a task has finished.
