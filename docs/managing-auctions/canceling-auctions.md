---
title: "Canceling Auctions"
description: "Cancel any scheduled or running auction at any time, even after bids are placed. Learn what happens to bids and bidders when you cancel."
---

You can cancel any **Scheduled** or **Running** auction at any time, even if bids have already been placed. You choose a reason each time you cancel, and it's saved in the auction's activity log.

:::warning

Cancellation is final and cannot be undone. Canceled auctions cannot be republished or edited. If you only need to stop bidding for a while, [pause the auction](/managing-auctions/pausing-auctions) instead.

:::

:::info

Canceling an auction takes effect immediately. Shoppers will see the auction as **Canceled**, bidding stops right away, and the item can no longer be purchased through that auction.

:::

### What happens when an auction is canceled

- The auction status changes to **Canceled** in the admin, and the auction moves to the **Canceled** tab of the **Auctions** list.
- The reason you selected is saved in the auction's [Activity log](/managing-auctions/activity-logs).
- The auction page on the storefront updates immediately to show that it has been canceled.
- Customers can no longer place bids.
- The item is no longer available for purchase through the auction, even if a customer had already added it to their cart before the cancellation.

### Cancel an auction

#### 1. Open the auction

In the admin, go to the auction you want to stop and open its **Auction Details** page.

#### 2. Select Cancel auction

Open **More actions** and select **Cancel auction**.

#### 3. Select a reason

The confirmation window explains that cancellation is final and asks you to select a reason. **Auction created in error** is selected by default, so choose the reason that fits.

| Reason |
|---|
| Auction created in error |
| Item withdrawn from sale |
| Inventory no longer available |
| Listing information requires correction |
| Duplicate listing detected |
| Technical or system issue |
| Compliance or policy concerns |
| Seller-requested cancellation |
| Administrative cancellation |
| Suspicious activity detected |
| Other reason |

![Cancel 1 auction? window saying cancellation is final, with the list of reasons, Auction created in error selected, and Keep auction and Cancel auction buttons](/img/docs/managing-auctions/canceling-auctions-1.png)

#### 4. Confirm the cancellation

Click **Cancel auction**. The auction is marked as **Canceled** immediately. To close the window without canceling, click **Keep auction**.

#### 5. Confirm the storefront result

On the storefront, customers will see the auction as canceled and will no longer be able to bid or complete a purchase for that auction item.

![Storefront view of a canceled auction showing the auction status as Canceled](/img/docs/managing-auctions/canceling-auctions-2.png)

### Cancel several auctions at once

In the **Auctions** list, select the auctions, then click **Set as canceled** in the bulk actions bar. The **Cancel 5 auctions?** window asks for one reason that's saved for all of them. Click **Cancel auctions** to confirm, or **Keep auctions** to go back. See [Bulk Actions](/managing-auctions/bulk-actions).

You can also cancel an auction with a reason from the [Shopify product page](/products/product-auction-history).

### Sell the item again after canceling

A canceled auction can't be republished. To offer the item again, relist it into a new or existing event. Canceled auctions can be relisted when the product still has available inventory. See [Relisting Auctions](/managing-auctions/relisting-auctions).

### Important behavior to know

- Cancellation is available for both **Scheduled** and **Running** auctions.
- Placed bids do not prevent cancellation.
- A reason is saved with every cancellation.
- Cancellation is final: a canceled auction can't be republished or edited, but it can be relisted.
- Auctions can also be canceled automatically, for example when a product runs out of stock (depending on your [Auction automation](/automation/auction-automation) settings), or when a paused auction reaches the [Cancellation timeout](/managing-auctions/pausing-auctions#auto-cancel-paused-auctions).
