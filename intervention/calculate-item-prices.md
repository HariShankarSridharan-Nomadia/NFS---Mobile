---
description: "Calculate the price of each item and the total of the intervention, with the tax."
---

# Calculate the Price of the Items

## Overview

The **Items** page can calculate a price for each item in two ways:

* From the **product catalog**: the app multiplies the unit price of each product by its quantity.
* From a **custom external service**: the app sends the items to a web address that your company defines, and gets the prices back. For each item, the service now returns the price without tax, the tax amount and the price with tax, and for the intervention the tax rate and the total. Before, it returned only the total.

The price is calculated automatically when you increase or decrease a quantity. You don't need to start the calculation yourself. If your company has set up a calculation web address, the app uses it. If not, the prices come from the product catalog.

## Before you begin

* The intervention is in progress. See [Start an Intervention](start-an-intervention.md).
* The intervention has items. See [Add Items to an Intervention](add-items-to-an-intervention.md).
* Your administrator has set up the price calculation. See [Price Calculation Setup](../configuration/price-calculation-setup.md).

## Open the items

1. On the **Intervention** page, tap **Items**.
2. The **Items** page lists the items. **Items** and **Total price** are shown at the top, and they update as you change the quantities.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-status.png" alt="Items page with the total price" width="300"><figcaption><p>Items page with the total price</p></figcaption></figure>

## Calculate the price

The price is already calculated. To see the detail:

1. At the top right of the **Items** page, tap the receipt button.
2. The **Result** opens. For each item, it shows the quantity, the name and the price.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-result.png" alt="Result with the price of each item" width="300"><figcaption><p>Result with the price of each item</p></figcaption></figure>

At the bottom, check:

| Field | Description |
| ----- | ----------- |
| **VAT** | The tax. **--** means that no tax amount is given. |
| **Number of items** | The total number of items, for example **21**. |
| **Total price** | The total price, for example **€2,227.00**. |

3. Tap **Close** to return to the **Items** page.

<!-- REVIEW: confirm how the custom price service works with the new Items page (tax detail, and whether a struck-out price still exists). -->

## Finish the intervention

1. Have the intervention signed and add the photos, if your company requires them. See [Sign an Intervention](sign-an-intervention/README.md).

<figure><img src="../.gitbook/assets/nfs-mobile-price-signature.png" alt="Signature" width="300"><figcaption><p>Signature</p></figcaption></figure>

2. Tap **Finish**, then **Confirm**.

<figure><img src="../.gitbook/assets/nfs-mobile-price-finish.png" alt="Finish the intervention" width="300"><figcaption><p>Finish the intervention</p></figcaption></figure>

3. Wait for the message that confirms that the intervention is completed.

<figure><img src="../.gitbook/assets/nfs-mobile-price-completed.png" alt="Intervention completed" width="300"><figcaption><p>Intervention completed</p></figcaption></figure>

## What NFS receives

When you finish the intervention, the app sends the prices to NFS:

* The **total with tax** and the **total without tax** of the appointment.
* For each item that has a price, three amounts, saved in its product order details: the total without tax, the tax amount and the total with tax.

An item for which the service returned no price, for example an item added in the app, has **0** in these fields.

The calculation works offline like the other data of the intervention. If there is no network when you finish, the data is kept and sent when the network is back.

<!-- REVIEW: the demo checks the values in NFS in the product list, and the three amounts of each item are mapped to the fields quantity5, quantity6 and quantity7. Confirm the meaning of each (without tax, tax amount, with tax), and whether the price is also recalculated automatically when you remove an item. The team said it is not, today. -->

## Related topics

* [Add Items to an Intervention](add-items-to-an-intervention.md)
* [Price Calculation Setup](../configuration/price-calculation-setup.md)
* [Finish an Intervention](finish-an-intervention.md)
