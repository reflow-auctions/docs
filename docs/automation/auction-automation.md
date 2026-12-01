---
title: "Auction automation"
description: "Set the built-in rules Reflow Auctions applies to auction products: their Shopify status and theme template during and after an auction, and what happens when they change."
---

Reflow Auctions applies **Built-in rules** to every auction product. They keep a product from being hidden or changed while bidding or payment is in progress, which could break bids or invoices. You can adjust the rules, but you can't turn them off.

![Built-in rules in Settings > Automation with rules for while Reflow manages the product, the Exceptions, and when Reflow stops managing the product](/img/docs/settings/auction-automation-1.png)

:::note

If **Built-in rules** don't appear in **Settings > Automation**, they aren't enabled for your store yet.

:::

## Open the built-in rules

#### 1. Open Reflow Auctions

From your Shopify admin, go to **Apps**, then open **Reflow Auctions**.

#### 2. Open Settings

Select **Settings** from the app navigation.

#### 3. Select Automation

Select **Automation**. **Built-in rules** is the first section on the page.

#### 4. Save your changes

After you change a rule, click **Save** in the save bar at the top of the page.

The rules are grouped into three parts. Each one has a **Condition** and an **Action**. Actions with a lock icon are fixed and can't be changed.

## While Reflow manages the product

Reflow manages a product from when it's added to an auction until the auction is completed and fully paid.

| Action | What it does |
|---|---|
| **Set product status to Active** | The product is set to **Active** in Shopify. This action is fixed. |
| **Set product theme template to** | The theme template the product uses during the auction. |

### Choose the product theme template

Open the **Set product theme template to** list and pick a template from your live theme, or **None (not recommended)**.

![Set product theme template to list open, showing templates from the live theme and None (not recommended) selected](/img/docs/settings/auction-automation-2.png)

- **A template:** while the auction runs, products use this template. If it includes the Reflow app blocks, the list shows **Includes Reflow app blocks**. If it shows **No Reflow app blocks**, Reflow adds the auction widget to the template automatically. Click **Add blocks in theme editor** to choose where the widget appears.
- **None (not recommended):** each product keeps its own template, and Reflow adds the auction widget to it automatically. Where the widget appears depends on your theme, so it may not fit every layout. Click **Set up a template in theme editor** to create a template with the auction block.

:::tip

We recommend a template with the Reflow auction block, so the auction widget appears exactly where you want it on every auction product.

:::

You need permission to manage themes to change the template. Without it, the section shows *You need permission to manage themes to change this setting.*

If the selected template is removed from your live theme, a warning asks you to select another template.

## Exceptions

**Exceptions** decide what happens when a product is changed during an auction, in Shopify admin or another app.

| Condition | Action | Options |
|---|---|---|
| **If product status or product theme template is changed** | **Pause the auction** (default) | **Pause the auction** or **Change it back** |
| **If product goes out of stock** | **Pause the auction** (default) | **Pause the auction** or **Cancel the auction** |
| **If product is deleted** | **Cancel the auction** | Fixed |

- **Pause the auction:** bidding stops until you fix the product and resume the auction. See [Pausing and Resuming Auctions](/managing-auctions/pausing-auctions#automatic-pauses).
- **Change it back:** Reflow sets the product's status, and its template if you chose one, back to the rule values. The auction keeps running, and the change is recorded in the auction's activity log.
- **Cancel the auction:** the auction is canceled. *Cancellation is final and cannot be undone. Canceled auctions cannot be republished.* See [Canceling Auctions](/managing-auctions/canceling-auctions).

### Limit of 5 changes back per hour

If another app or a team member keeps changing the product, Reflow doesn't keep changing it back forever. Reflow changes a product's status or template back at most **5 times within an hour**. If it's changed again after that, Reflow stops changing it back and pauses the auction with the reason **Product kept being changed outside Reflow**.

The auction's activity log says, for example, *Stopped changing the product status back after 5 attempts in 1 hour.* Find what's changing the product, then [resume the auction](/managing-auctions/pausing-auctions#resume-an-auction). Resuming starts the count again.

:::warning

If another app also manages product statuses or templates, choose **Pause the auction**, or make sure that app leaves auction products alone. Otherwise the two apps keep undoing each other's changes until the auction is paused.

:::

## When Reflow stops managing the product

Reflow stops managing a product once:

- The auction is canceled, or
- The auction is completed and any invoice is paid, canceled or expired, or there was no winner.

Reflow applies these actions **once**. After that, the product is fully yours again.

| Action | Options |
|---|---|
| **Set product status to** | **Draft** (default), **Unlisted**, **Active** or **Archived** |
| **Set product theme template to** | A template from your live theme, or **None** to keep the product's template as it is |

## See these rules when publishing

When you publish auctions, a confirmation window summarizes how these rules will change the products in Shopify. See [Review product changes before publishing](/auction-setup/auctions#review-product-changes-before-publishing).

## Auto-cancel paused auctions

The Automation settings also include **Auto-cancel paused auctions**. Set the **Cancellation timeout** in hours (24 by default, up to 168) to cancel paused auctions that keep an event from closing. See [Auto-cancel paused auctions](/managing-auctions/pausing-auctions#auto-cancel-paused-auctions).

## Troubleshooting

### Built-in rules aren't visible

The rules may not be enabled for your store yet. Contact support to confirm availability.

### The Auction Widget doesn't appear

- Confirm the Reflow Auctions [app embed](/theme-setup/app-embed) is enabled in the live theme.
- Confirm the product has an active auction.
- If you selected a template, confirm it still exists in the live theme.

### An auction was paused unexpectedly

Open the auction's activity log to see the reason. If the product's status or template was changed, either change it back and resume the auction, or choose **Change it back** under **Exceptions**. See [Automatic pauses](/managing-auctions/pausing-auctions#automatic-pauses).

### A product has an unexpected status after the auction

Check **When Reflow stops managing the product**. Reflow applies that status once the auction is canceled, or once it's completed and any invoice is closed.

## Related pages

- **[Pausing and Resuming Auctions](/managing-auctions/pausing-auctions)**

  Pause and resume auctions, and fix the product issues that paused them.

- **[App Embed](/theme-setup/app-embed)**

  Enable Reflow Auctions in your live theme so auction widgets can appear.

- **[Auction collections](/automation/auction-collections)**

  Keep Shopify collections of running, scheduled, Buy It Now and ending-soon auctions up to date automatically.

- **[Shopify Flow](/automation/shopify-flow)**

  Build separate workflows triggered by Reflow Auctions events and auction activity.
