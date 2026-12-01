---
title: "Auctions"
description: "Create auctions from your Shopify products or collections and apply shared settings like start time, end time, starting bid, and bid increment."
---

Create auctions by selecting products from your Shopify catalog and assigning them to an event. You can add products one by one or browse by collection, then apply shared auction settings like start time, end time, starting bid, and bid increment to all selected items at once.

When you add products to an event, the system creates one auction for each eligible product you select.

## How auction creation works

- Select products individually or by collection.
- Apply default settings in bulk to all products in the current batch.
- Choose whether the auctions should be saved as **Draft** or made **Active**.
- Return later to adjust settings for individual auctions if needed.

:::tip

If you still need to configure details like Buy It Now, it is best to create auctions as **Draft** first and publish them after review.

:::

## Create auctions for an event

#### 1. Open the event

Go to the event where you want to create auctions. Auctions are always created inside a specific event.

![Event page with the Add auction button highlighted in the top right corner](/img/docs/auction-setup/auctions-1.png)

#### 2. Select products or collections

Choose products from your Shopify catalog. You can browse individual products or switch to collections to add multiple products more efficiently.

![Add products or collections window showing selectable products for auction creation](/img/docs/auction-setup/auctions-2.png)

#### 3. Set the default auction parameters

Enter the settings you want applied to all selected products in this batch.

#### 4. Choose Draft or Active

Decide whether to save the auctions as **Draft** or publish them immediately. This choice determines whether the auctions are visible in the magazine right away.

When you publish, a window may show the changes Reflow Auctions will make to the products in Shopify. See [Review product changes before publishing](#review-product-changes-before-publishing).

#### 5. Review individual auctions if needed

After the auctions are created, you can open any individual auction and adjust its settings without changing the others.

## Setting default auction parameters

The **Properties** panel lets you apply the same starting values to every product you are adding in the current batch. This is the fastest way to create many auctions with consistent timing and bidding rules.

![image](/img/docs/auction-setup/auctions-3.png)

### Available default settings

- **Start date**: The date the auction becomes scheduled or begins running.
- **Start time**: The exact time the auction starts.
- **End date**: The date the auction is set to end.
- **End time**: The exact ending time for the auction.
- **Starting bid**: The amount bidders see as the opening bid.
- **Bid increment**: The amount each new bid must increase by.
- **Remaining time**: The countdown shown during active bidding, if your setup uses timed extensions.
- **Additional time**: The amount of extra time added when late bids extend the auction.

### How these defaults are applied

- Every eligible product you add in the current batch receives the same default values.
- You can still edit an auction individually after it has been created.
- Changing the values in the panel affects the products you are creating now, not previously created auctions.

:::note

Default auction parameters are useful when a group of products should follow the same schedule and bidding structure. If some items need different settings, create them first with shared defaults, then open those auctions individually to fine-tune them.

:::

### Best practices for default settings

- Double-check the time zone shown on the screen before publishing active auctions.
- Use a starting bid and bid increment that fit the value of the products in the batch.
- Create auctions as **Draft** if you still need to review item-specific details.
- If you are adding many items from a collection, confirm the default settings before saving so all auctions are created correctly the first time.

## Draft vs. Active auctions

When you create auctions, their initial status depends on the action you choose and the start date you set.

- **Draft**: The auction is saved but not shown in the magazine.
- **Active**: The auction is published and may appear as scheduled or running, depending on the start date and time.

This gives you flexibility to prepare auctions in advance, review them, and publish only when everything is ready.

## Review product changes before publishing

When you publish auctions, Reflow Auctions can show what it will change on the products in Shopify before anything is published. The window is titled **Publish 1 auction?**, **Publish 5 auctions?** or, when you publish to an event, **Publish 5 auctions to "Event name"?**.

It appears wherever you publish:

- When you create auctions for an event and choose to publish them
- When you click **Publish** on a draft auction's **Auction Details** page
- When you use **Set as active** in the [bulk actions](/managing-auctions/bulk-actions) of the **Auctions** list
- When you publish an auction from the [Shopify product page](/products/product-auction-history#create-an-auction-from-the-product-page)

:::note

The window is shown only when the product rules in **Settings > Automation** are available for your store. See [Auction automation](/automation/auction-automation).

:::

![Publish 15 auctions to "Event 01-12-2026"? window showing Product status: Active, a warning about status changes and stock, Change these in Settings, Don't show this again, and Cancel and Publish buttons](/img/docs/auction-setup/auctions-4.png)

### What the window shows

| Section | What it tells you |
|---|---|
| **Product template** | The theme template the products use during the auction, and whether it stays the same after the auction or changes to another template once the auction is over and any invoice is closed. Shown only when a template is set in your Automation settings. |
| App blocks check | Under the template name: **Includes Reflow app blocks**, or a warning when the auction template doesn't include Reflow app blocks. |
| **Product status: Active** | Products are set to **Active** for the auction. The text says whether they stay **Active** afterwards or change to the status you chose in Automation settings, such as **Draft**. |
| Warning | What happens if the product's status or template is changed while the auction is live (Reflow changes it back, or the auction is paused), and what happens if the product runs out of stock (the auction is paused or canceled). |

These details come from your [Auction automation](/automation/auction-automation) settings. Click **Change these in Settings** to open them in a new tab.

### Publish or go back

- Click **Publish** to publish the auctions with these product changes.
- Click **Cancel** to close the window without publishing.

If the template has no Reflow app blocks, you can add them in the theme editor from **Settings > Automation** before you publish.

### Stop showing the window

Select **Don't show this again** before you click **Publish**. This applies only to you, not to other staff members. The window shows again if any of these Automation settings change.

## What to check before saving

- The correct event is selected.
- Your product list only includes items you want to turn into auctions.
- Start and end dates are correct.
- Starting bid and bid increment match your auction strategy.
- You have chosen the right initial status: **Draft** or **Active**.

:::warning

If a product is invalid or has already been added to another auction, you may need to remove it from the batch before you can save successfully.

:::
