# Shopify watch fields by topic

Use these names in [Shopify field watches](shopify-field-watches.md) on shops with preview access. This list follows the 2027-01 Shopify Events catalog used by Mechanic.

Copy the exact spelling from the topic you want. For example, `shopify/variants/change watch:price,compareAtPrice` runs when either price changes. The fields you choose control when the task runs. [Check the event data](shopify-field-watches.md#read-the-event-in-liquid) before using a value in Liquid.

Where you see `metafield.namespace.key`, replace the namespace and key with your own, as in `metafield.custom.rating`. A path ending in `.*` covers the supported changes in that group.

## `shopify/products/change`

* `bundleComponents.*`
* `bundleComponents.quantity`
* `bundleComponents.quantityOption`
* `category`
* `combinedListing.*`
* `combinedListing.combinedListingChildren.*`
* `combinedListing.combinedListingChildren.parentVariant`
* `combinedListing.combinedListingChildren.product`
* `combinedListingRole`
* `descriptionHtml`
* `giftCardTemplateSuffix`
* `handle`
* `media`
* `metafield.namespace.key`
* `options.*`
* `options.linkedMetafield.*`
* `options.linkedMetafield.key`
* `options.linkedMetafield.namespace`
* `options.name`
* `options.optionValues.*`
* `options.optionValues.linkedMetafieldValue`
* `options.optionValues.name`
* `options.optionValues.swatch.*`
* `options.optionValues.swatch.color`
* `options.optionValues.swatch.image`
* `options.position`
* `productType`
* `requiresSellingPlan`
* `seo.*`
* `seo.description`
* `seo.title`
* `status`
* `tags`
* `templateSuffix`
* `title`
* `vendor`

## `shopify/variants/change`

* `barcodes`
* `compareAtPrice`
* `inventoryPolicy`
* `media`
* `metafield.namespace.key`
* `position`
* `price`
* `productVariantComponents.*`
* `productVariantComponents.quantity`
* `requiresComponents`
* `showUnitPrice`
* `taxable`
* `title`

## `shopify/variants/create`

Use this topic without `watch:`.

## `shopify/variants/delete`

Use this topic without `watch:`.

## `shopify/orders/change`

* `cancellation`
* `customAttributes`
* `displayFinancialStatus`
* `displayFulfillmentStatus`
* `email`
* `lineItems.*`
* `lineItems.currentQuantity`
* `lineItems.customAttributes`
* `lineItems.discountedTotalSet.*`
* `lineItems.discountedTotalSet.presentmentMoney`
* `lineItems.discountedTotalSet.shopMoney`
* `lineItems.discountedUnitPriceAfterAllDiscountsSet.*`
* `lineItems.discountedUnitPriceAfterAllDiscountsSet.presentmentMoney`
* `lineItems.discountedUnitPriceAfterAllDiscountsSet.shopMoney`
* `lineItems.discountedUnitPriceSet.*`
* `lineItems.discountedUnitPriceSet.presentmentMoney`
* `lineItems.discountedUnitPriceSet.shopMoney`
* `lineItems.duties`
* `lineItems.merchantEditable`
* `lineItems.originalTotalSet.*`
* `lineItems.originalTotalSet.presentmentMoney`
* `lineItems.originalTotalSet.shopMoney`
* `lineItems.priceAfterAllDiscountsBeforeTaxesSet.*`
* `lineItems.priceAfterAllDiscountsBeforeTaxesSet.presentmentMoney`
* `lineItems.priceAfterAllDiscountsBeforeTaxesSet.shopMoney`
* `lineItems.quantity`
* `lineItems.taxLines`
* `metafield.namespace.key`
* `note`
* `paymentTerms.*`
* `paymentTerms.paymentSchedules.*`
* `paymentTerms.paymentSchedules.completedAt`
* `paymentTerms.paymentSchedules.dueAt`
* `paymentTerms.paymentSchedules.issuedAt`
* `phone`
* `risk.*`
* `risk.assessments`
* `risk.recommendation`
* `shippingAddress.*`
* `shippingAddress.address1`
* `shippingAddress.address2`
* `shippingAddress.city`
* `shippingAddress.company`
* `shippingAddress.coordinatesValidated`
* `shippingAddress.countryCodeV2`
* `shippingAddress.firstName`
* `shippingAddress.lastName`
* `shippingAddress.latitude`
* `shippingAddress.longitude`
* `shippingAddress.phone`
* `shippingAddress.provinceCode`
* `shippingAddress.zip`
* `shippingLines`
* `subtotalPriceSet.*`
* `subtotalPriceSet.presentmentMoney`
* `subtotalPriceSet.shopMoney`
* `tags`
* `totalCapturableSet.*`
* `totalCapturableSet.presentmentMoney`
* `totalCapturableSet.shopMoney`
* `totalDiscountsSet.*`
* `totalDiscountsSet.presentmentMoney`
* `totalDiscountsSet.shopMoney`
* `totalPriceSet.*`
* `totalPriceSet.presentmentMoney`
* `totalPriceSet.shopMoney`
* `totalReceivedSet.*`
* `totalReceivedSet.presentmentMoney`
* `totalReceivedSet.shopMoney`
* `totalRefundedSet.*`
* `totalRefundedSet.presentmentMoney`
* `totalRefundedSet.shopMoney`
* `totalRefundedShippingSet.*`
* `totalRefundedShippingSet.presentmentMoney`
* `totalRefundedShippingSet.shopMoney`
* `totalShippingPriceSet.*`
* `totalShippingPriceSet.presentmentMoney`
* `totalShippingPriceSet.shopMoney`
* `totalTaxSet.*`
* `totalTaxSet.presentmentMoney`
* `totalTaxSet.shopMoney`
* `totalTipReceivedSet.*`
* `totalTipReceivedSet.presentmentMoney`
* `totalTipReceivedSet.shopMoney`

## `shopify/customers/change`

* `addressesV2.*`
* `addressesV2.address1`
* `addressesV2.address2`
* `addressesV2.city`
* `addressesV2.company`
* `addressesV2.countryCodeV2`
* `addressesV2.firstName`
* `addressesV2.lastName`
* `addressesV2.latitude`
* `addressesV2.longitude`
* `addressesV2.phone`
* `addressesV2.provinceCode`
* `addressesV2.zip`
* `amountSpent`
* `dataSaleOptOut`
* `defaultAddress`
* `defaultEmailAddress.*`
* `defaultEmailAddress.marketingOptInLevel`
* `defaultEmailAddress.marketingState`
* `defaultEmailAddress.marketingUpdatedAt`
* `defaultEmailAddress.openTrackingLevel`
* `defaultEmailAddress.sourceLocation`
* `defaultPhoneNumber.*`
* `defaultPhoneNumber.smsMarketingConsent.*`
* `defaultPhoneNumber.smsMarketingConsent.optInLevel`
* `defaultPhoneNumber.smsMarketingConsent.sourceLocation`
* `defaultPhoneNumber.smsMarketingConsent.state`
* `defaultPhoneNumber.smsMarketingConsent.updatedAt`
* `firstName`
* `image`
* `lastName`
* `lastOrder`
* `locale`
* `metafield.namespace.key`
* `multipassIdentifier`
* `note`
* `numberOfOrders`
* `productSubscriberStatus`
* `state`
* `tags`
* `taxExempt`
* `taxExemptions`
* `verifiedEmail`

## `shopify/inventory_items/change`

* `countryCodeOfOrigin`
* `countryHarmonizedSystemCodes`
* `harmonizedSystemCode`
* `measurement.*`
* `measurement.weight.*`
* `measurement.weight.unit`
* `measurement.weight.value`
* `provinceCodeOfOrigin`
* `requiresShipping`
* `sku`
* `tracked`
* `trackedEditable`
* `unitCost`
* `variants`
