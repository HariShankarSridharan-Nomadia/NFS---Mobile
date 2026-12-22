---
description: "Record the items that you use or sell during an intervention, and check their price."
---

# Add Items to an Intervention

## Overview

The **Items** page lists the products linked to an intervention, with their number and their total price. A label on each item compares what you used with what was planned. You add items from the **Catalogue**, or by scanning their barcode.

This topic covers the Redesigned Items (Article) Module in NFS Mobile.

## Before you begin

* The intervention is in progress. See [Start an Intervention](start-an-intervention.md#open-the-intervention).

## Open the Items page

1. On the **Intervention** page, tap **Items** in the icons at the top. The number on the icon shows how many items the intervention contains.
2. The **Items** page opens. **Items** and **Total price** are shown at the top.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-planned.png" alt="Items page with the planned items" width="300"><figcaption><p>Items page with the planned items</p></figcaption></figure>

For each item, the list shows its name, its reference, its planned quantity, its unit price without tax and the quantity used. A barcode icon is shown under an item that has a barcode.

## Compare with the planned quantities

The coloured label of an item tells you where you stand.

| Label | Meaning |
| ----- | ------- |
| **-1 · 7 planned** | You used less than planned: 1 of the 7 planned items is missing. |
| **+2 · 4 planned** | You used 2 more than the 4 planned. |
| **Compliant · 3 planned** | You used exactly the 3 planned. |
| **Unplanned** | The item was not planned for this intervention. |

<figure><img src="../.gitbook/assets/nfs-mobile-items2-list-status.png" alt="Items with their planned quantity labels" width="300"><figcaption><p>Labels of the planned quantities</p></figcaption></figure>

## Change the quantities

1. Tap the plus button of an item to add one.
2. Tap the minus button to remove one.
3. Check the label of the item and the **Total price** at the top. The price is calculated automatically when you increase or decrease a quantity, so there is no calculate button to tap.
4. When the list is correct, tap **Validate**.

To see the product sheet of an item, see [View the Details of an Item](view-item-details.md). To remove an item completely, see [Remove an Item](remove-an-item.md).

<!-- REVIEW: confirm what Validate does, and why some quantities are shown in red (they seem to be higher than the stock). -->

## Search the catalog

1. On the **Items** page, tap **Add**. The **Catalogue** opens and shows the number of items found.
2. The items are grouped by family, with their number. Each item shows its stock and its unit price.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-catalogue.png" alt="Catalogue grouped by family" width="300"><figcaption><p>Catalogue grouped by family</p></figcaption></figure>

| Stock | Meaning |
| ----- | ------- |
| **Out of stock** | There is none left in your stock. |
| A number, for example **50 in stock** | The quantity that is available. |

3. To search, tap **Search an item**, type a name, for example **hammer**, and tap the check mark. Tap the cross to clear the search.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-search.png" alt="Search results in the catalogue" width="300"><figcaption><p>Search results</p></figcaption></figure>

### Filter by product family

1. Tap the filter button next to the search field.
2. In **Families**, select the product families to display.
3. Tap **Apply**. A number on the filter button shows that a filter is active.
4. To select every family again, tap **Show all**.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-families.png" alt="Families filter" width="300"><figcaption><p>Families filter</p></figcaption></figure>

## Add items from the catalog

1. In the **Catalogue**, tap the plus button of an item. The item is highlighted, and you can change its quantity with the plus and minus buttons.
2. Tap **View items** at the bottom to return to the **Items** page. The button shows the number of items.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-catalogue-added.png" alt="Items selected in the catalogue" width="300"><figcaption><p>Items selected in the catalogue</p></figcaption></figure>

## Add an item by scanning its barcode

1. In the **Catalogue**, tap the barcode button next to the search field.
2. In **Scan the article**, place the barcode in the frame. Tap the flash button in a dark place, or the keyboard button to type the code.
3. The **Item details** page of the item opens. Set the quantity, then tap **Done**.

<figure><img src="../.gitbook/assets/nfs-mobile-items2-scan.png" alt="Scan the article" width="300"><figcaption><p>Scan the article</p></figcaption></figure>

## Check the price

1. On the **Items** page, tap the receipt button at the top right.
2. Read the **Result**, then tap **Close**. See [Calculate the Price of the Items](calculate-item-prices.md).

## Troubleshooting

| Message or problem | What to do |
| ------------------ | ---------- |
| **No items match your search. Please refine your search criteria.** | Change the search text, or open the families filter and tap **Show all**. |
| **Loading products** | Wait while the catalogue loads. |

## Related topics

* [View the Details of an Item](view-item-details.md)
* [Scan or Enter a Serial Number](scan-a-serial-number.md)
* [Remove an Item](remove-an-item.md)
* [Price Calculation Setup](../configuration/price-calculation-setup.md)
* [Fill in the Report](report.md)
* [Finish an Intervention](finish-an-intervention.md)
