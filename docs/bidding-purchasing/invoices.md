---
title: "Invoices"
description: "Track every auction invoice in one place, filter by status or customer, cancel, resend or reopen invoices, and edit invoices from the Invoice details page."
---

The **Invoices** page lists every invoice Reflow Auctions creates for your customers. Use it to see which invoices are still waiting for payment, which were paid, and which expired or were canceled. From here you can open any invoice, cancel invoices, or resend the invoice email.

:::info

Invoices are part of [Auction Cart & Checkout](/bidding-purchasing/auction-cart-checkout). When a customer wins an auction, Reflow Auctions creates an invoice and emails it to them. The invoice then appears on this page.

:::

## Invoices page

In the Reflow Auctions app, open **Invoices** from the app navigation.

![Invoices page showing the All, Open, Completed, Canceled and Expired tabs and a table of invoices with status and payment status badges](/img/docs/bidding-purchasing/invoices-1.png)

### Invoice table columns

| Column | What it shows |
|---|---|
| **Invoice** | The invoice number, for example `#INV1061`. You can change the prefix in [Invoice number prefix](/bidding-purchasing/auction-cart-checkout#invoice-number-prefix). |
| **Customer** | The customer the invoice was sent to. |
| **Subtotal** | The total for the items on the invoice, before shipping and taxes. |
| **Status** | Where the invoice is in its lifecycle. See [Invoice statuses](#invoice-statuses). |
| **Sale type** | How the items were sold, for example **Auction**. |
| **Payment status** | The payment state of the invoice. See [Payment statuses](#payment-statuses). |
| **Created date** | When the invoice was created. |
| **Last updated** | When the invoice last changed, for example when it was paid, expired or edited. |

Click any row to open the [Invoice details page](#invoice-details-page).

### Invoice statuses

| Status | Meaning |
|---|---|
| **Open** | The invoice is waiting for payment. Only open invoices can be canceled or resent. |
| **Completed** | The customer paid and a Shopify order was created. |
| **Canceled** | You canceled the invoice. It can no longer be paid. |
| **Expired** | The customer didn't pay before the payment deadline. You can [reopen the invoice](#reopen-an-expired-invoice) to give them more time. |

How long an invoice stays open is set by **Invoice expiration time** in [Checkout settings](/settings/checkout-settings). A reopened invoice uses the deadline you set when you reopened it.

### Payment statuses

The **Payment status** column shows the most useful payment detail for each invoice:

- **Invoice open**: the invoice is open and not paid yet.
- **Paid**: the customer paid in full.
- **Payment expired**: the invoice expired without payment.
- **Invoice canceled**: the invoice was canceled.

For completed invoices, the payment status follows the Shopify order. You may also see **Payment pending**, **Payment authorized**, **Partially paid**, **Partially refunded**, **Payment refunded** or **Payment voided**.

### Tabs

Use the tabs above the table to switch between **All**, **Open**, **Completed**, **Canceled** and **Expired** invoices. The **Open** tab shows how many invoices are currently waiting for payment.

### Search, filter and sort

- **Search** by invoice number or customer name.
- **Filter** by status, customer, subtotal range, or a date range. For the date range, choose whether to filter by **Created date** or **Last updated**.
- **Sort** by invoice number, subtotal, status, sale type, payment status, created date or last updated. By default, the newest invoices are shown first.

You can also choose which columns to show and reorder them.

## Bulk actions

Select one or more invoices with the checkboxes to see the bulk actions.

![Invoices table with three open invoices selected and the Set as canceled bulk action shown above the table](/img/docs/bidding-purchasing/invoices-2.png)

### Cancel several invoices

#### 1. Select the invoices

Tick the checkbox next to each invoice you want to cancel.

#### 2. Click Set as canceled

Click **Set as canceled** above the table.

#### 3. Confirm

In the confirmation window, click **Cancel invoices**. The invoices move to the **Canceled** tab.

:::warning

Canceling an invoice can't be undone. The customer can no longer pay it.

:::

### Resend several invoices

Click **Resend invoices** to send the invoice email again to every selected invoice. Each email goes to the customer's email address saved on the invoice. To send an invoice to a different address, resend it from the [Invoice details page](#resend-an-invoice) instead.

When the emails have been sent, you'll see how many invoices were resent.

### Invoices that can't be changed

Bulk actions only work on **Open** invoices. If your selection includes invoices that can't be changed, a banner lists them with the reason, for example:

- The invoice is **Completed**, **Canceled** or **Expired**.
- The customer is blocked or has no email address (resend only).

Click **Uncheck them** in the banner to remove those invoices from your selection, then try again. If some emails couldn't be delivered, click **Resend them** in the banner to try those invoices again.

## Invoice details page

Click an invoice in the table to open its details.

![Invoice details page for an open invoice showing its payment deadline, products list, customer card, payment section, and View event and More actions buttons](/img/docs/bidding-purchasing/invoices-3.png)

At the top of the page you'll see the invoice number, its status and payment status, and when it was last updated. Open and expired invoices also show their **Payment deadline**. Use the arrows in the top right to move to the previous or next invoice without going back to the list.

The page has these sections:

- **Products**: every item on the invoice with its price and quantity. Items that can't be sold anymore are listed first with the reason. See [Unavailable items](#unavailable-items).
- **Customer**: the customer's name, linked to their profile, and their email address. **Shipping** and **Billing address** show **Will be available after payment** until the customer pays.
- **Payment**: the subtotal and number of items. **Discount**, **Shipping**, **Estimated taxes** and **Total** show **TBD** until the customer checks out, because Shopify calculates them when the order is placed.
- **Removed**: items that were removed from the invoice. Shown only when there are any.
- **Activity**: a timeline of what happened to the invoice, such as when it was sent, resent, or edited, and when an item became unavailable. Click **Show more** to see older entries.

For a **Completed** invoice, a banner shows when the order was created, with a link to **View the related order** in Shopify.

### View the event

Click **View event** to open the event the auctions on this invoice belong to.

### Unavailable items

If an item on an open invoice can't be sold anymore, for example because its product is out of stock, the customer isn't charged for it. They can still pay for the rest of the invoice.

A banner shows how many items are no longer available, and each of them has a badge with the reason.

![Open invoice with a banner saying 2 items are no longer available and won't be charged, and items marked Product is in draft and Out of stock](/img/docs/bidding-purchasing/invoices-12.png)

Common reasons include:

| Reason | What it means |
|---|---|
| **Out of stock** | The product has no available inventory in Shopify. |
| **Product is in draft** or **Product is archived** | The product's status was changed in Shopify. |
| **Product was deleted** | The product no longer exists in Shopify. |
| **Auction was canceled** | The item's auction was canceled after it was added to the invoice. |

An item that is **Out of stock**, **Product is in draft** or **Product is archived** is added back to an open invoice automatically once you fix the problem in Shopify, for example by restocking the product or setting it to **Active**. If you don't expect the item to become available again, remove it from the invoice.

Customers are [notified on your storefront](/storefront-features/storefront-notifications-for-bidders#invoice-item-notifications) when an item becomes unavailable and when it's available again.

### Remove items from an invoice

You can remove items from **Open** and **Expired** invoices, whether or not the items are still available.

#### 1. Remove the items

Click the **×** next to the item you want to remove. To remove all unavailable items from an open invoice at once, click **Remove** in the banner.

The items move to the **Removed** section, and a save bar appears at the top of the page.

#### 2. Save the changes

Check the new subtotal in the **Payment** section, then click **Save** in the save bar to apply the change, or **Discard** to keep the invoice as it was.

![Invoice with unsaved changes showing Discard and Save buttons, an updated subtotal for 11 items, and a Removed section listing the removed items](/img/docs/bidding-purchasing/invoices-13.png)

#### What happens after removing items

- The removed items stay listed in the **Removed** section, and the removal is recorded in the **Activity** section.
- If the invoice is **Open** and still has at least one available item, the customer automatically gets an updated invoice email. The email lists the removed items separately.
- If the invoice is **Expired**, the customer isn't emailed. They get an email if you [reopen the invoice](#reopen-an-expired-invoice).

:::warning

You can't add an item back to the invoice after saving.

:::

:::note

An invoice must have at least one item. You can't remove the last item; cancel the invoice instead.

:::

### Resend an invoice

Resend the invoice email when a customer can't find it or needs it sent to a different address. Only **Open** invoices can be resent.

![Payment section of an open invoice with the Resend invoice button highlighted](/img/docs/bidding-purchasing/invoices-4.png)

#### 1. Click Resend invoice

In the **Payment** section, click **Resend invoice**.

#### 2. Check the recipient

The **Send invoice** window shows the sender address, the recipient, and a preview of the email. The **To** field is filled in with the customer's email address. Change it if the customer wants the invoice sent somewhere else.

![Send invoice window with From and To fields and a preview of the auction invoice email with a Complete your purchase button](/img/docs/bidding-purchasing/invoices-5.png)

#### 3. Send the invoice

Click **Send invoice**. A confirmation appears, and the resend is added to the **Activity** section.

:::tip

The email uses your **Auction Invoice** email template. To change its text, see [Auction Invoice Emails](/settings/auction-invoice-emails).

:::

:::note

**Resend invoice** isn't available while you have unsaved changes to the invoice. Save or discard them first.

:::

### Remove the buyer's fee

You can remove the [buyer's fee](/settings/buyers-fee) from a single invoice, for example as a courtesy to a customer. This works for **Open** and **Expired** invoices that have a buyer's fee, and doesn't change your buyer's fee settings or any other invoice.

#### 1. Click Remove buyer's fee

On the invoice details page, open **More actions** and select **Remove buyer's fee**.

![Open invoice with the More actions menu showing Remove buyer's fee and Cancel invoice](/img/docs/bidding-purchasing/invoices-9.png)

#### 2. Review the new total

The **Remove buyer's fee** window shows how the buyer's fee and the invoice total will change. The fee is removed from every item on the invoice that has one. You can't remove it from only some of the items.

![Remove buyer's fee window showing the buyer's fee for 4 items changing from $20.00 to $0.00 and the invoice total from $44.00 to $24.00](/img/docs/bidding-purchasing/invoices-10.png)

#### 3. Confirm

Click **Remove buyer's fee**. You'll see **Buyer's fee removed**, and the customer pays the new total.

The buyer's fee stays listed under each item, crossed out and marked **Removed**. The change and who made it are recorded in the **Activity** section.

![Invoice item with its Buyer's Fee line marked Removed and the $5.00 amount crossed out, above a Payment section with a $24.00 subtotal](/img/docs/bidding-purchasing/invoices-11.png)

:::warning

You can't add the buyer's fee back to the invoice after removing it. Reflow's usage charge still applies.

:::

:::tip

The customer isn't emailed automatically when you remove the fee. To let them know about the new total, [resend the invoice](#resend-an-invoice) while it's **Open**. The email shows the removed fee crossed out.

:::

### Reopen an expired invoice

If a customer missed the deadline, you can reopen their **Expired** invoice and give them a new payment deadline. The customer pays the same invoice, so you don't need to relist the items.

An expired invoice shows a **Payment deadline passed** banner with the date it expired. From then on, its items are no longer reserved for the customer, so an invoice can be reopened only while all its items are still available for that customer.

#### 1. Click Reopen invoice

On the invoice details page, open **More actions** and select **Reopen invoice**. If you've changed the invoice, save or discard the changes first.

![Expired invoice with the Payment deadline passed banner and the More actions menu open on Reopen invoice](/img/docs/bidding-purchasing/invoices-6.png)

#### 2. Set the new payment deadline

In the **Reopen invoice?** window, check the **Date** and **Time** under **New payment deadline**. They're prefilled by adding your [invoice expiration time](/settings/checkout-settings#invoice-expiration-time) to the current time. You can choose any date and time in the future, in your store's time zone.

![Reopen invoice? window with the new payment deadline set to Dec 14, 2026 at 1:15 PM CST, and Cancel and Reopen invoice buttons](/img/docs/bidding-purchasing/invoices-7.png)

#### 3. Confirm

Click **Reopen invoice**. Reflow Auctions updates the invoice's products first, and the page shows the progress under **Reopening invoice**. When it's done, you'll see **Invoice reopened** and the invoice is **Open** again.

![Reopening invoice progress showing Products remaining (4 of 4)](/img/docs/bidding-purchasing/invoices-8.png)

#### What happens after reopening

- The customer gets an email with the new payment deadline and the existing payment link.
- Items, prices and the buyer's fee stay the same.
- The new deadline is shown at the top of the invoice details page. If the customer doesn't pay by then, the invoice expires again.
- If [Last chance reminders](/settings/last-chance-reminders) are on, the customer can get a reminder before the new deadline.
- The **Activity** section records who reopened the invoice and the new deadline.

:::note

If the email can't be sent, for example because the customer has no email address, the invoice is still reopened and the reason is shown in **Activity**. You can then [resend the invoice](#resend-an-invoice).

:::

#### If the invoice can't be reopened

When something blocks reopening, the window shows **This invoice can't be reopened** and lists the unavailable items with the reason for each one.

| Reason | What it means |
|---|---|
| **Sold** | The item was already sold. The order number is shown when it's known. |
| **Out of stock** | The product has no available inventory. |
| **Committed to another auction** or **Committed to a paused auction** | The item is in another auction, for example because you relisted it. |
| **Assigned to another buyer** | The item is on another customer's open invoice. |
| **Auction was canceled** or **Auction is in draft** | The item's auction is no longer completed. |
| **Product is in draft** or **Product is archived** | The product's status in Shopify doesn't allow reopening the invoice. |
| **Product was deleted** | The product no longer exists in Shopify. |

To reopen the invoice with the remaining items, click **Remove from invoice** in the window. This removes all the unavailable items listed. At least one item must still be available; if none are, the invoice can't be reopened.

Two other things can block reopening:

- **The customer is banned.** Unban the customer first. See [Bidder status](/bidders/bidder-status).
- **The invoice has more than 70 items.** Remove items until it has 70 or fewer.

If reopening fails after you confirm, you'll see **Invoice couldn't be reopened. Check Activity for details.** The invoice stays **Expired**, and you can try again once the problem is fixed.

### Cancel an invoice

#### 1. Click Cancel invoice

On the invoice details page, open **More actions** and select **Cancel invoice**.

#### 2. Confirm

Click **Cancel invoice** in the confirmation window. To go back without canceling, click **Keep invoice**.

The invoice status changes to **Canceled** and the customer can no longer pay it. This can't be undone.

## Related pages

- [Auction Cart & Checkout](/bidding-purchasing/auction-cart-checkout)
- [Checkout settings](/settings/checkout-settings)
- [Last chance reminders](/settings/last-chance-reminders)
- [Draft orders](/bidding-purchasing/draft-orders)
