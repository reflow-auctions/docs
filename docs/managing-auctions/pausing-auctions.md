---
title: "Pausing and Resuming Auctions"
description: "Pause a scheduled or running auction to stop bidding for a while, then resume it with the remaining time, its original end time or a new end time."
---

Pause an auction when you need to stop bidding for a while without canceling it, for example to correct the listing or while inventory is temporarily unavailable. Existing bids and reserved inventory are kept, and you can resume the auction when you're ready.

![Auctions list with the Paused tab and a Paused auction at the top of the table](/img/docs/managing-auctions/pausing-auctions-1.png)

## What happens when an auction is paused

- The auction status changes to **Paused**. Paused auctions appear in the **Paused** tab of the **Auctions** list, and the Dashboard and event pages show a **Paused** count.
- Bidding stops until the auction is resumed. Existing bids and reserved inventory are kept.
- Bidders are notified that the auction has been paused and that bidding is temporarily unavailable. They're notified again when it resumes.
- The pause and its reason are recorded in the auction's [Activity log](/managing-auctions/activity-logs), along with who paused it.
- You receive an **Auction paused** notification in the [Notification Center](/settings/notification-center).

:::info

Unlike [canceling](/managing-auctions/canceling-auctions), pausing can be undone. Pause an auction when you plan to continue it, and cancel it when it should not continue.

:::

## Pause an auction

You can pause **Scheduled** and **Running** auctions. Draft, completed, canceled and already paused auctions can't be paused, and neither can an auction whose winner has already been sent a draft order.

#### 1. Open the auction

On the **Auctions** page, open the auction's **Auction Details** page.

#### 2. Select Pause auction

Open **More actions** and select **Pause auction**.

#### 3. Choose a reason and confirm

Select a reason for the pause, then click **Pause auction**. The reason is saved in the auction's activity log.

| Reason |
|---|
| Auction created in error |
| Item temporarily withdrawn from sale |
| Inventory temporarily unavailable |
| Listing information requires correction |
| Duplicate listing detected |
| Technical or system issue |
| Compliance or policy concerns |
| Seller-requested pause |
| Administrative pause |
| Suspicious activity detected |
| Other reason |

### Pause several auctions at once

In the **Auctions** list, select the auctions you want to pause, click **Pause** in the bulk actions bar, choose a reason and confirm. Auctions that can't be paused are listed so you can uncheck them and try again. See [Bulk Actions](/managing-auctions/bulk-actions).

## Resume an auction

#### 1. Open the paused auction

Open the **Paused** tab on the **Auctions** page, then open the auction's **Auction Details** page.

#### 2. Click Resume auction

Click **Resume auction** at the top of the page.

#### 3. Choose when the auction ends

Select one of the options, then click **Resume auction**.

| Option | What happens |
|---|---|
| **Add back the paused time** | The auction continues for the time it had left when it was paused. Its end time is pushed back by however long the pause lasted. The window shows the new end date. |
| **Keep original end time** | The auction ends at its originally scheduled time. This option isn't available if the original end time has already passed. |
| **Choose a new end time** | Pick a new **End date** and **End time** in your store's time zone. The new end time must be in the future and after the auction's start time. |

The auction returns to **Scheduled** or **Running**, depending on its start time, and bidding is available again.

![Resume selected auctions window with Add back the paused time, Keep the original end times and Choose a new end time options](/img/docs/managing-auctions/pausing-auctions-2.png)

### Resume several auctions at once

In the **Auctions** list, select paused auctions and click **Resume** in the bulk actions bar. The **Resume selected auctions** window offers the same options:

- **Add back the paused time**: each auction gets the time it had left when you paused it.
- **Keep the original end times**: auctions end when they were scheduled to. Any auction whose end time has already passed won't resume.
- **Choose a new end time**: all selected auctions end at the time you pick.

## Resolve product issues before resuming

An auction can only be resumed when its product is ready for auction again. If it isn't, the app shows **Some selected auctions can't be modified** with a **Resolve product issues** link.

| Product issue | How to fix it |
|---|---|
| The product is in **Draft** status, **Unlisted** or **Archived** | Set the product to **Active** |
| The product doesn't use the auction template | Assign the auction product template set in [Auction automation](/automation/auction-automation) |

![Resolve product issues window listing Draft and Archived products linked to the selected auctions, with Save changes](/img/docs/managing-auctions/pausing-auctions-3.png)

#### 1. Open Resolve product issues

Click **Resolve product issues** in the error banner.

#### 2. Select the issues to fix

Select the product statuses or issues you want Reflow Auctions to fix. Each row shows how many products and selected auctions it affects.

Products set to **Active** become visible on every sales channel they're published to.

#### 3. Save and resume

Click **Save changes**. When the products are updated, return to the table and resume the auctions again. Uncheck any auctions whose issues you didn't fix.

An auction also can't be resumed if its product is already in another active auction, or if its inventory is no longer available.

## Automatic pauses

Reflow Auctions can pause an auction automatically when something happens to its product during the auction. The reason is shown in the auction's activity log.

| Reason | When it happens |
|---|---|
| **Inventory unavailable** | The product runs out of stock |
| **Product became Draft**, **Product became Unlisted** or **Product became Archived** | The product's status is changed in Shopify or by another app |
| **Product template changed** | The product's theme template is changed |
| **Shopify could not apply the automatic Product update** | Shopify rejected a product update Reflow Auctions needed to make |
| **Product status could not be checked in Shopify** or **Product template could not be checked in Shopify** | Reflow Auctions couldn't confirm the product's status or template |
| **Product kept being changed outside Reflow** | The product's status or template was changed back by Reflow Auctions 5 times within an hour and was changed again |

Whether a status, template or stock change pauses the auction depends on your [Auction automation](/automation/auction-automation) settings. Resume automatically paused auctions the same way as manually paused ones, after fixing the product issue.

## Auto-cancel paused auctions

An event can't finish, and can't be archived, while any of its auctions is paused. To keep a forgotten paused auction from holding an event open, Reflow Auctions cancels paused auctions automatically after a timeout.

The timeout starts when a paused auction begins blocking the event from closing: when the event's other auctions have ended and its estimated end time has passed. If the auction was paused later than that, the timeout starts when it was paused.

For example, with the default timeout of 24 hours, an event's estimated end time is Monday at 6 pm, and its last running auction ends at 8 pm. A paused auction in that event is canceled on Tuesday at about 8 pm, unless you resume or cancel it first.

### Warning before auctions are canceled

When the timeout starts, you receive a warning so you have time to resume or cancel the auctions yourself. For example, with the default timeout, you're warned about 24 hours before the auctions are canceled.

The warning appears in the [Notification Center](/settings/notification-center) with a title such as **5 paused auctions will be canceled in 1 hour**. It names the event and up to three of the auctions, and shows the date and time when they'll be canceled.

![Notification Center open on the Dashboard with a new notification saying 5 paused auctions will be canceled in 1 hour unless you resume them](/img/docs/managing-auctions/pausing-auctions-5.png)

Select the notification to open the event with only those paused auctions listed. The **From notification** filter is applied to the list.

The same warning is sent by email to your active **Email recipients** in **Settings** > **Notifications**. The email lists all the affected auctions and has a **Go to Paused auctions** link.

You get a separate warning for each event, and for auctions in the same event that will be canceled at different times. If you change the **Cancellation timeout** while auctions are waiting to be canceled, you get a new warning with the updated time.

### What happens when a paused auction is auto-canceled

- The auction status changes to **Canceled**, and it moves to the **Canceled** tab.
- The activity log records that the auction was canceled automatically because it stayed paused and kept the event from closing for the **Cancellation timeout**.
- You receive a **Paused auction automatically canceled** notification listing the affected auctions.
- Buyers can no longer buy the item through that auction, even if it's already in their cart, and open offers on it expire.
- The product is released, as with any canceled auction. Your [Auction automation](/automation/auction-automation) settings decide its status and template afterwards.
- Once no other auctions are blocking it, the event finishes and can be archived.

### Change the cancellation timeout

#### 1. Open Automation settings

In Reflow Auctions, go to **Settings** and select **Automation**.

#### 2. Set the Cancellation timeout

In **Auto-cancel paused auctions**, enter the **Cancellation timeout** in whole hours, from 1 to 168 hours (7 days). The default is 24 hours.

![Automation settings with the Auto-cancel paused auctions section and a Cancellation timeout of 3 hours](/img/docs/managing-auctions/pausing-auctions-4.png)

#### 3. Save your changes

Save the settings. The new timeout applies to paused auctions that are still waiting.

:::warning

Auto-cancel can't be undone. Canceled auctions can't be republished. Resume or cancel paused auctions yourself before the timeout runs out if you want to decide what happens to them.

:::

## Related pages

- [Auction Statuses](/managing-auctions/auction-statuses)
- [Canceling Auctions](/managing-auctions/canceling-auctions)
- [Bulk Actions](/managing-auctions/bulk-actions)
- [Activity Logs](/managing-auctions/activity-logs)
- [Auction automation](/automation/auction-automation)
