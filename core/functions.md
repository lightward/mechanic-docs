---
description: Build, test, and publish Shopify rules for discounts, bundles, and checkout in Mechanic.
---

# Functions

Functions let you change what happens while a customer shops. Give a shopper three T-shirts for $30, split a two-pack into the items you’ll ship, or ask for a gift message before checkout. You can build and test a rule in Mechanic without writing code.

In the builder, you choose the conditions to check and what should happen when they match. Shopify runs the published rule with the cart and checkout data it supplies. Use a [task](tasks/README.md) for work that responds to an event or a schedule, such as tagging the resulting order, emailing a customer, or sending fulfillment details to another service. Checkout does not wait for a task or its actions.

Functions are included in your Mechanic subscription. In the app, open **Functions** to create your first rule.

## What can a function do?

| Function type | Example |
| --- | --- |
| Discount | Offer three eligible T-shirts for $30 when they would otherwise cost more. Discounts can apply to items, an order, or shipping. |
| Cart and checkout validation | When the cart mixes products tagged `preorder` with regular items, block checkout and ask the buyer to order them separately. |
| Cart Transform | Expand a two-pack into a black shirt and a white shirt, or merge matching cart lines into a kit. |
| Delivery customization | Hide express shipping for items that need extra preparation time. |
| Payment customization | Show “Bank deposit” as “Wholesale transfer” and move it to the top of the list for wholesale buyers. |

A merged kit costs the sum of its components. Use one-time purchases for bundles. Shopify rejects bundle operations on lines with a selling plan. [Shopify’s Cart Transform limits](https://shopify.dev/docs/api/functions/latest/cart-transform#invalid-scenarios)

Delivery and payment rules can hide, rename, or reorder options Shopify already offers. In the rule, enter the full option name Shopify supplies to the Function, including capitalization and parentheses. A payment method’s name can differ from its label in checkout. Try the rule in your shop’s checkout. Shopify can ignore a change to a restricted payment method even when the rule matches in the test cart. [Shopify’s payment customization restrictions](https://shopify.dev/docs/api/functions/latest/payment-customization#plan-and-geographical-restrictions)

## Shopify plan requirements

All five Function types above are available through Mechanic on Shopify Basic, Grow, Advanced, and Plus. You can build a rule from scratch on any of these plans. [Shopify’s guide to checkout customization](https://shopify.dev/docs/apps/build/checkout/technologies)

- **Payment methods in the United States and Canada.** On Basic, Grow, and Advanced, you can customize non-credit-card methods such as bank deposit. Changes to credit card options require Shopify Plus. Shopify also has rules for individual methods, such as wallets, that apply even on Plus. [Payment customization by plan and region](https://help.shopify.com/en/manual/checkout-settings/checkout-customization)
- **Automatic discounts at the register.** Each location where you want the discount to apply needs POS Pro. This applies to in-person sales. You can offer an automatic discount online on Basic and up. [Discounts in Shopify POS](https://help.shopify.com/en/manual/sell-in-person/shopify-pos/discount-management)
- **Bundles.** You can expand a bundle into components or merge items into a bundle on Basic and up. Shopify also offers a Plus-only operation for overriding a cart line’s price or appearance. Mechanic’s bundle builder supports expanding and merging only. [Shopify’s Cart Transform API](https://shopify.dev/docs/api/functions/latest/cart-transform)

## Try a discount with a test cart

Choose **Create function** to start from a blank rule or a starting point. Use the **Test cart** to check which items qualify and what the buyer pays. For a first walkthrough, [offer three items for $30](../resources/tutorials/offer-three-items-for-30.md).

A rule can have up to 12 paths and 20 saved test carts. If a rule has several paths, the first path whose conditions match decides the outcome. If that path gives a discount on an item that is missing from the cart, the buyer gets no discount and later paths are skipped. To allow a later offer in that situation, add **Cart contains an item** to the first path and select the reward item.

For a different offer, open **Every second item half price**. One $18 shirt stays at $18. Add a $14 shirt and the pair costs $25. With two of each, both $14 shirts get the discount.

To try real items, choose **Try with my products** in the test cart. You can choose variants and test their selling prices before granting permission to publish. If the rule needs collection membership, product metafields, or other details the picker didn’t supply, Mechanic explains which product data it needs. You can keep testing with a sample cart.

If every item is a one-time variant from your shop, **Open in storefront** opens those items and quantities in a new tab. For a code discount, the link also carries the code you entered in the test cart. If the code contains a comma, enter it at checkout. The storefront uses published rules. Values you entered in the tester, such as customer tags, stay in the builder.

### Choose what shoppers see at checkout

For an automatic discount, enter a **Label shown to shoppers** under **Discount settings**. You can keep a descriptive Function name for your team and show buyers a shorter label, such as “Bundle savings”. Leaving the label blank uses the Function name.

To give one path its own label, open its **Then** step and choose **Customize label for this outcome**. When the discount applies, the test cart shows the matching path’s label beside the savings. A path with no override uses the discount’s default label. Code discounts show the code the buyer entered.

## Set a price or amount off from a variant metafield

If each variant has its own wholesale price, store that price in Shopify. Mechanic calculates the discount from the current selling price for each eligible unit.

For a variant selling at 7,000 with a metafield value of 1,000, choose the discount type based on what the number means.

| Discount type | What 1,000 means | Discount per unit | Price after this discount |
| --- | --- | ---: | ---: |
| **Fixed price per item** | The price the buyer should pay | 6,000 | 1,000 |
| **Amount off each unit** | How much to subtract | 1,000 | 6,000 |

### Give tagged customers wholesale prices

1. In Shopify, create a **Decimal** metafield on product variants, such as `custom.wholesale_price`. Enter each variant’s wholesale price in your shop currency. Leave the field blank on variants that should keep their regular price.
2. In Mechanic, go to **Functions → Create function → Give a discount → Create blank rule**. Choose an automatic discount.
3. Under **When**, choose **Customer tag** and enter your wholesale tag, such as `hkr`.
4. Under **Then**, choose **Selected items** and **Fixed price per item**. Set **Price source** to **Variant metafield** and enter `custom.wholesale_price` in **Price metafield**. Check which items qualify under **Discounted items**.
5. In **Test cart → Edit cart**, enter the customer tag and a value under **Sample amounts** for each variant you want to test. Try two units, a variant with no value, and a cart without the tag. Check your discount combinations before publishing.

To subtract an amount instead, choose **Amount off each unit**. Set **Amount source** to **Variant metafield** and enter the namespace and key in **Amount metafield**.

A fixed price keeps an already lower selling price. An amount off can reduce the price to zero. Missing, invalid, zero or negative values give no discount. Shopify supplies the exchange rate at checkout. Mechanic converts and rounds each value to the cart currency before multiplying by quantity. A value that rounds to zero gives no discount. Enter sample amounts in the test cart’s currency.

Changing a variant’s metafield in Shopify updates the discount without republishing the Function. The discount applies in the cart and checkout. Showing wholesale prices on product pages requires separate storefront work.

To change **Discount type** after selecting a metafield, switch the source back to **Enter a price** or **Enter an amount** first. Then choose the new type and reselect the metafield.

If the source selector is missing, choose **Apply to eligible units** under **Reward quantity**, clear **Limit discounted units**, and turn off compare-at pricing if selected.

## Set a discount percentage from a metafield

Use a metafield when the percentage varies by item or customer. For example, you can store 10 on one variant and 15 on another. A shopper buying both gets 10% off the first and 15% off the second. You can update those values in Shopify without republishing the Function.

In the **Then** step of a discount, choose **Selected items** under **Discount applies to** and select **Percentage off**. Under **Percentage source**, choose where the rate comes from. Enter the namespace and key, such as `custom.discount_percent`, in **Percentage metafield**.

| Percentage source | Where to store the rate |
| --- | --- |
| **Product metafield** | On the product, for all its eligible variants. |
| **Variant metafield** | On each variant, so sizes or colors can have different rates. |
| **Customer metafield** | On the customer's profile, for all their eligible items. |
| **Variant metafield by tier (JSON)** | On each variant, with a separate rate for each tier. See the example below. |

Use a number greater than 0 and at most 100, with up to two decimal places. For 12.5% off, enter `12.5`. A missing or invalid rate, such as `12.5%`, gives that item no discount. Mechanic uses the first matching path even if the rate is missing.

Metafield rates apply to every eligible unit at its selling price. If **Percentage source** is missing, choose **Apply to eligible units** under **Reward quantity** and clear **Limit discounted units** and **Calculate from the compare-at price**.

### Give members different rates on the same variant

Suppose a $20 tote costs $16 for Gold members and $18 for Silver members. The customer's tier determines which path matches. The variant holds the two percentages.

1. In Shopify, set a customer metafield such as `custom.tier` to `gold` or `silver`. On the tote variant, store `{"gold":20,"silver":10}` in a JSON metafield called `custom.rates`.
2. In Mechanic, choose **Functions → Create function → Give a discount → Create blank rule**. Under **When**, add a **Customer metafield** condition. Enter `custom.tier`, choose **Equals** and enter `gold`.
3. Under **Then**, choose **Selected items** and **Percentage off**. Select **Variant metafield by tier (JSON)**, enter `custom.rates` and set **Tier key** to `gold`. Check **Discounted items** to make sure the tote is eligible.
4. Open the first path’s actions menu and choose **Duplicate path**. On the copy, change the **Metafield value** under **Otherwise, if** and the **Tier key** under **Then** to `silver`. The key selects the percentage. The **When** condition determines who qualifies.
5. In **Test cart → Edit cart**, set the quantity to one **Canvas tote** and zero for the other items. Choose **Known customer** under **Customer identity**. Enter `gold` for the test customer’s `custom.tier`. Under **Sample percentages**, enter `20` for the tote in the gold tier and `10` in the silver tier.
6. Check that the tote costs $16. Change the test customer’s tier to `silver` and check for $18. Try a guest or a different tier and check for the full $20. The test cart uses your sample values. It doesn't read a real customer's profile.

**Equals** compares the exact stored text. To accept any nonempty customer metafield, choose **Has a value** instead. Neither condition matches a guest or a customer with no value. You can use customer metafield conditions with any Function type.

### Limits when using metafields

* Use one customer metafield key across conditions, customer percentages and customer-specific variant limits in a rule. Product percentages and product filters also share one product metafield key.
* For discounts based on variant metafields, every path must use a variant metafield. You can use up to two distinct variant metafield keys. Use each key consistently for money, percentages or a JSON tier map. This type of discount can't also use product metafield filters or cart and line attributes.
* Tier keys are case-sensitive. Use 1–64 characters from `A–Z`, `a–z`, `0–9`, `_` and `-`. Keep the JSON object flat and small because Shopify supplies it for every cart line.
* To switch an already published discount to or from variant metafields, create a new Function. You also need a new Function to switch between an automatic discount and a discount code.

## Limit a discount to customer segments

To offer a discount to existing Shopify customer segments, open **Discount settings → Eligible customers** and choose **Selected Shopify segments**. Paste a Shopify segment link or enter its numeric ID. Choose **Add segment** to include another group. Shopify allows [up to 5 segments for an automatic discount and 100 for a discount code](https://help.shopify.com/en/manual/discounts/managing-discounts).

A buyer must belong to at least one selected segment to qualify for any path. The conditions on that path must also match. For example, if you restrict the tote offer to a wholesale segment, a Gold customer outside that segment pays $20.

In **Test cart → Edit cart**, turn **Test buyer belongs to a selected segment** on and off to simulate both cases. Mechanic needs `read_customers` to verify your segment selection when you [publish](#publish-your-rule).

To change eligibility later, edit the selected segments or choose **All customers**, save the draft and publish again. Shopify can take several minutes to apply eligibility changes at checkout, even after confirming the update. Check with an eligible customer and an ineligible customer before announcing the offer.

## Offer a discount in store

To offer three T-shirts for $30 at the register, open **Discount settings** and set **Eligible checkouts** to **Shopify POS only**. The same three shirts now cost $30 in POS and $50 in a checkout outside POS. This setting covers every path in the rule.

Choose **Specific POS locations** to run the offer at selected stores. Enter one location name per line, exactly as it appears in **Settings → Locations** in Shopify. Update the rule if you rename a location or import it into another shop. To run the offer everywhere Shopify supports it except at the register, choose **Exclude Shopify POS**.

<figure><img src="images/functions-pos-location.png" alt="Specific POS locations selected, with Downtown entered as the eligible location"><figcaption><p>Enter Downtown to offer the discount at that register.</p></figcaption></figure>

In **Test cart**, choose **Edit cart** and change **Test checkout**. For a location-specific offer, try a listed location and an unlisted one. Mechanic verifies the location name when you publish. To confirm that the location has POS Pro for automatic discounts, open **Point of Sale → Settings → POS Pro Subscription** in Shopify admin. [Manage POS subscriptions by location](https://help.shopify.com/en/manual/sell-in-person/getting-started/shopify-pos-from-admin/add-locations)

## Check a variant date at checkout

Use **Variant date outside window** to block checkout when a selected item’s date falls outside the range you allow. Shopify checks the date again when it evaluates the cart, even if the buyer added the item yesterday. The range moves with your store’s calendar. Today and both endpoints count.

| What you sell | Variant Date metafield | Days allowed before today | Days allowed after today |
| --- | --- | ---: | ---: |
| Bakery boxes for pickup today | `custom.pickup_date` | 0 | 0 |
| Workshops starting today through 30 days from now | `custom.class_date` | 0 | 30 |
| Back issues from the last 60 days, including today | `custom.issue_date` | 59 | 0 |

Each row is a separate example. Choose the products this rule checks using a product tag, collection, variant or product metafield. If a selected variant’s date is missing or invalid, the condition matches. Fill in dates for existing variants before you publish. Use the same variant date metafield across all paths of a Function.

### Block checkout for expired back issues

A newspaper store sells today’s issue and the previous 59 days of back issues. Someone adds the oldest available issue to their cart just before midnight. When Shopify checks that cart the next day, the issue has expired. A validation can ask the buyer to remove it, even if the store’s daily task hasn’t run yet.

1. In Shopify, create a **Date** metafield on product variants, such as `custom.issue_date`. Set the date on every issue, including existing variants. Give the back-issues product a dedicated tag such as `back-issues`.
2. In Mechanic, choose **Functions → Create function → Block a checkout → Create blank rule**. Under **When**, add **Variant date outside window**.
3. Enter `custom.issue_date` in **Variant date metafield**. Set **Days allowed before today** to **59** and **Days allowed after today** to **0**. Today counts as one of the 60 days. Shopify uses your store’s time zone.
4. Open **Item filters** and set **Product tag** to `back-issues`. You can also select a collection, a variant or a product metafield. A tag on the product covers new variants automatically.
5. Under **Then**, enter a message like “This issue is unavailable. Remove it and select an issue from the last 60 days.”

In this example, future issues are also unavailable. A buyer can remove the unavailable issue and keep the other products in their cart.

### Test a cart across midnight

Under **Test cart → Edit cart**, use a matching item and enter `2024-01-12` as its sample date. Set **Store date at checkout** to March 11, 2024. The issue is still eligible. Change only the store date to March 12. The checkout message should appear. Remove the issue and check that the remaining cart can proceed.

These dates only affect the test cart. At checkout Shopify reads the variant metafield. If a [task](tasks/README.md) creates new variants, have it set that field when it creates each one. The validation doesn’t change stock or hide dates on the storefront.

## Publish your rule

**Save draft** keeps your work in Mechanic. If an earlier version of the rule is live, shoppers continue to get that version.

Some starting points apply to all items. For an offer such as **Three items for $30**, choose the eligible collection from your shop before publishing. For an item discount, choose **Edit** beside **Discounted items** on the relevant path, select the variant or collection, and save the draft. If any are missing during review, choose **Choose missing resources**.

If your saved rule needs more Shopify access, choose **Review Shopify permissions** above the test cart. You can keep testing while access is pending.

To see why Mechanic needs a permission, open **Settings → Permissions** in Mechanic. Each required permission links to the saved Functions that use it. For example, a discount appears under `write_discounts`. A condition based on the buyer’s previous order count uses data Shopify supplies to the Function during checkout.

When you’re ready, open **Live checkout** and choose **Publish saved version**. Review what each path will do, then choose **Confirm publish**. Wait for Shopify’s confirmation. If Mechanic says the rule is too complex to publish, simplify the conditions or reuse the same item filters across paths, then check the test carts again. If the change is still awaiting confirmation, use **Check publication again**. For a scheduled discount, its start and end dates determine when shoppers can receive it.

## Check what shoppers are getting

If checkout gives a different result than your draft, choose **Test published version** under **Live checkout**. It runs the same test cart against the last confirmed rule. While Shopify is confirming a change, this button reads **Test last confirmed version**.

When you open a published discount, validation, delivery, or payment function, Mechanic asks Shopify whether it has recorded a checkout error. **Live checkout** shows when Mechanic checked. If Shopify reports an error, you’ll see when it was first recorded for that function type. If the check is unavailable, you can still test the published version.

For Cart Transform, or to share logs for a reported error, go to **Settings → Apps** in Shopify admin, select **Mechanic**, and open **Functions**. When Shopify offers **Share logs**, you can send the previous 24 hours of activity to Mechanic support. Individual live runs are visible to developers in Shopify’s Dev Dashboard. [Shopify’s guide to sharing Function logs](https://help.shopify.com/en/manual/apps/managing-apps#share-function-logs)

## What happens if your subscription lapses?

When Mechanic suspends your shop for billing, it pauses your published Functions. Checkout can continue applying a rule until Shopify confirms the pause. Discount codes, schedules, and usage history are preserved.

When your subscription becomes active again, Mechanic automatically restores the last published version of each eligible Function it paused for billing. Rules you deactivated, archived Functions, and expired discounts stay off. Unpublished edits stay in the draft. You can check the pause and restore in the Function’s publication history.

## Deactivate, archive, or delete a function

A shop can keep up to 100 Functions in **Current**, across all five types. Drafts, live rules, and deactivated rules each use one slot. Archiving a deactivated rule frees its slot and keeps its history. Restoring it uses a slot again.

Shopify also limits how many Functions can be active at once. Across all apps on your store, you can have up to 25 [discount Functions](https://shopify.dev/docs/api/functions/latest/discount) and up to 25 each of [cart and checkout validations, delivery customizations, and payment customizations](https://shopify.dev/changelog/posts/shopify-functions-25-functions-limit). Each app can have one active [Cart Transform](https://shopify.dev/docs/api/functions/latest/cart-transform) per store, so you can publish one through Mechanic.

To stop a live rule, open **Live checkout**, choose **Deactivate**, and confirm. Once Shopify confirms, choose **Archive function** to remove it from **Current**. You can open it under **Functions → Archived** to see its publication history or test an earlier published version. **Restore to list** returns it to **Current** as inactive. Publishing it again is a separate step.

<figure><img src="images/functions-archived.png" alt="An archived function with Restore to list above its retained publication history"></figure>

If a saved draft has never had a publication attempt, you can delete it and its saved test carts. Save or discard pending edits, then choose **Function actions → Delete draft**.

## Use a rule in another shop

To reuse a rule in another shop, choose **Function actions → Export JSON**, then **Import function** in the destination shop. Select that shop’s products and collections, test the imported draft, and publish it when ready.

## Connect a form and a function

A form can collect a gift message on the cart page, a function can require it for gift-wrapped items at checkout, and a task can email it after fulfillment. Follow the [gift-wrap checkout tutorial](../resources/tutorials/require-a-gift-message-for-wrapped-items.md) to connect all three.

You can also [write a Function with your AI assistant](../resources/tutorials/write-a-function-with-ai.md) and review its test carts in the builder.
