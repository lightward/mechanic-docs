# Existing information blocks

If you already have an information block, you can still edit and publish it in **Forms**. New setups use [Customer account and Order status forms](account-and-order-forms.md). You cannot create, duplicate, or import an information block.

## What customers see

Open your existing block and check **Message source**.

- **Fixed message** shows the same text to everyone who can see the block. Edit the text and publish your changes to update it.
- **Use a metafield** shows the current text from the selected customer or order. Choose **Change metafield** to check the owner, namespace, and key. Only use a value intended for the customer to read. Empty or unsupported values hide the block.

A task or another integration can update the selected text metafield. Customers see the new value when they reload the page. The preview uses sample text. [Visibility conditions](account-and-order-forms.md#choose-when-it-appears) control who sees the block.

## If your block accepts questions

With **Open this form**, the customer’s answers go to the tasks subscribed to the form’s event topic. Submitting a question leaves the displayed message in place. A task must update the selected metafield for the message to change.

If you previously installed **Publish an order update for a customer**, its reply workflow still applies. Each question accepts one reply within seven days from the configured team address. Keep the subject unchanged and remove signatures and quoted text. The reply replaces the current order message if it hasn't changed since the question was sent. The customer can refresh the page to see it. There is no conversation history.

This behavior is specific to that installed task. The [request email starters](account-and-order-forms.md#reply-to-a-request) let you reply directly to customers by email.
