---
title: "Challan PDF Invoice Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Challan and Challan Pro by WebAppick. See how PRO shows each Challan download button once on order details pages."
sidebar_label: "Challan"
slug: /plugins/challan
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify(
  {
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": [
      {
        "@type": "Question",
        "name": "Is compatibility with Challan (PDF Invoice & Packing Slip for WooCommerce) included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.0.4. Fluid Checkout Lite has no compatibility code for Challan (PDF Invoice & Packing Slip for WooCommerce)."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the Challan download button on the order details pages?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO shows Challan's order list actions, including \"Download Invoice\", among the order details actions. When \"Enable thank you page and order details optimizations\" is on, PRO removes the button that Challan adds after the order details table."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover Challan Pro?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. A separate part of the compatibility code covers Challan Pro and removes both the invoice download button and the credit note download button from after the order details table."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Challan or Challan Pro is active in its original folder and PRO is installed. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Can I use Challan and Challan Pro together?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Challan Pro deactivates the free Challan plugin when Challan Pro is activated. PRO has separate compatibility code for each edition, and only the Challan Pro compatibility code handles the credit note download button."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Challan (PDF Invoice & Packing Slip for WooCommerce)

Fluid Checkout PRO has compatibility code for Challan (PDF Invoice & Packing Slip for WooCommerce) and Challan Pro by WebAppick, available since PRO 2.0.4. It shows each Challan download button once on the order details pages. Fluid Checkout Lite has no compatibility code for Challan (PDF Invoice & Packing Slip for WooCommerce).

We recommend that you check the order details pages on a staging site before going live.

## Compatibility with this plugin

This compatibility code requires PRO. It loads automatically when Challan or Challan Pro is active in its original folder. There is no admin setting that turns this compatibility on or off.

Invoice download button (PRO): when "Enable thank you page and order details optimizations" is on, PRO removes Challan's "Download Invoice" button from after the order details table. PRO already shows Challan's order list actions, including "Download Invoice", among the order details actions.

Challan Pro and credit notes (PRO): with Challan Pro, PRO removes both the invoice download button and the credit note download button from after the order details table.

Orders list (PRO): PRO leaves the download actions in the My Account orders list unchanged.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). [PDF Invoices and Packing Slips compatibility](https://docs.fluidcheckout.com/compatibility/plugins/woocommerce-pdf-invoices-packing-slips/) covers a different invoice plugin.

![PRO order received page with the Challan invoice download button.](./img/challan-pro-order-received.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Challan and Challan Pro | None | Yes, since 2.0.4 |
| Invoice download button on the order details pages | No dedicated code | Removes the button from after the order details table when order details optimizations are on |
| Credit note download button with Challan Pro | No dedicated code | Removes the button from after the order details table |
| Download actions in the My Account orders list | No dedicated code | Unchanged |

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically when Challan or Challan Pro is active and PRO is installed.

This PRO setting is in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Thank you" > "Order details optimizations" | "Enable thank you page and order details optimizations" | On |

Challan has the setting "Download Invoice From My Account", which lets customers download invoices. The visible buttons also depend on the order statuses allowed in Challan.

Before going live: on a staging site, open an order on the order received page and in My Account. Check that customers can download the invoice, and with Challan Pro, the credit note. Also check the download actions in the orders list. Use an order status for which Challan allows customers to download invoices.

## Known issues

- Lite: Lite has no compatibility code for Challan or Challan Pro.
- Order details optimizations off: if "Enable thank you page and order details optimizations" is off, Challan keeps its standard buttons. This setting is on by default. Check the download buttons with your settings on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `webappick-pdf-invoice-for-woocommerce` for Challan or `webappick-pdf-invoice-for-woocommerce-pro` for Challan Pro. Check the plugin folder and the order details pages on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Challan (PDF Invoice & Packing Slip for WooCommerce) included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.0.4. Fluid Checkout Lite has no compatibility code for Challan (PDF Invoice & Packing Slip for WooCommerce).

### Where is the Challan download button on the order details pages?

PRO shows Challan's order list actions, including "Download Invoice", among the order details actions. When "Enable thank you page and order details optimizations" is on, PRO removes the button that Challan adds after the order details table.

### Does this compatibility code cover Challan Pro?

Yes. A separate part of the compatibility code covers Challan Pro and removes both the invoice download button and the credit note download button from after the order details table.

### Do I need to turn on compatibility with this plugin?

No. It loads automatically when Challan or Challan Pro is active in its original folder and PRO is installed. There is no admin setting that turns it on or off.

### Can I use Challan and Challan Pro together?

Challan Pro deactivates the free Challan plugin when Challan Pro is activated. PRO has separate compatibility code for each edition, and only the Challan Pro compatibility code handles the credit note download button.
