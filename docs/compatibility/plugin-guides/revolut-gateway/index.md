---
title: "Revolut Gateway Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Revolut Gateway for WooCommerce by Revolut. See how Lite adapts payment methods and what PRO adds to other pages."
sidebar_label: "Revolut Gateway"
slug: /plugins/revolut-gateway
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
        "name": "What does the compatibility code do for Revolut Gateway for WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adjusts the Revolut payment methods and pauses checkout updates while a Revolut payment window is shown. PRO prevents duplicate Revolut Pay buttons on the cart page and adds Revolut's promotional banner to the order received page."
        }
      },
      {
        "@type": "Question",
        "name": "Is Revolut Gateway for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.0.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.0.2."
        }
      },
      {
        "@type": "Question",
        "name": "When does Lite hide the place order button with Revolut?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite hides the place order button when Revolut Pay or the combined Revolut payment request method is selected. PRO also hides it for the separate Apple Pay and Google Pay methods added in Revolut 5.0.8."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO change Revolut's payment script at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The checkout page keeps Revolut's own payment script. PRO replaces Revolut scripts only on the PRO cart page and the PRO order received page."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Revolut Gateway for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Revolut Gateway for WooCommerce is active."
        }
      },
      {
        "@type": "Question",
        "name": "When is the warning shown when leaving the page restored after a Revolut payment?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When a Revolut payment window appears, Lite pauses checkout updates and disables the warning shown when leaving the page. Checkout updates resume when the payment window itself is removed. Selecting a payment method restores the warning shown when leaving the page."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Revolut Gateway for WooCommerce

Fluid Checkout has compatibility code for Revolut Gateway for WooCommerce by Revolut, available since Lite 4.0.2. Fluid Checkout adjusts the Revolut payment methods and pauses checkout updates while a Revolut payment window is shown. Fluid Checkout PRO adds its own compatibility code since PRO 3.0.2.

We recommend that you complete a test payment with each Revolut payment method on a staging site before going live, with Revolut in sandbox or test mode. Also cancel a payment in the Revolut payment window and check that you can continue the checkout. With PRO, check the Revolut Pay button on the cart page and the order received page. Before going live, confirm that the live site uses your live Revolut settings.

## Compatibility with Revolut Gateway for WooCommerce

The compatibility code loads automatically when Revolut Gateway for WooCommerce is active.

- Payment method titles: at checkout, Lite moves the Revolut information icon to the end of the payment method title for Revolut Pay and Revolut card payments.
- Payment in progress: when a Revolut payment window appears, Lite pauses checkout updates and disables the warning shown when leaving the page. Checkout updates resume when the payment window is removed.
- Payment method styles: Lite adjusts the layout of the Revolut Pay label and removes the extra content before and after Revolut's text for saving payment details.
- Place order button: Lite hides the place order button when Revolut Pay or the combined Revolut payment request method is selected. PRO also hides it for the separate Apple Pay and Google Pay methods added in Revolut 5.0.8.
- PRO cart page: when cart page optimizations are enabled, PRO clears the Revolut Pay express button area before showing the button, so the button is not duplicated when cart totals update.
- PRO order received page: when thank you page optimizations are enabled, PRO adds Revolut's promotional banner to the beginning of the order content and keeps the existing content.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Revolut Gateway for WooCommerce | Yes, since 4.0.2 | Included from Lite; additional PRO code since 3.0.2 |
| Revolut payment methods and payment window at checkout | Yes | Included from Lite; also hides the place order button for Revolut's separate Apple Pay and Google Pay methods |
| Revolut Pay express button on the PRO cart page | No dedicated compatibility code | Yes, when cart page optimizations are enabled |
| Revolut promotional banner on the PRO order received page | No dedicated compatibility code | Yes, when thank you page optimizations are enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Revolut Gateway for WooCommerce is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.
- PRO "Thank you" > "Order details optimizations" > "Enable thank you page and order details optimizations": on by default.

## Known issues

- Revolut scripts included with PRO: PRO replaces Revolut scripts only on the PRO cart page and the PRO order received page. The checkout page keeps Revolut's own payment script. PRO uses copies of the Revolut scripts included with it, so changes to those scripts in future Revolut releases are not picked up automatically. Check the cart and order received pages on a staging site after updating Revolut.
- Payment method titles: Lite does not change the payment method title after checkout processing has started.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `revolut-gateway-for-woocommerce`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Revolut Gateway for WooCommerce?

Lite adjusts the Revolut payment methods and pauses checkout updates while a Revolut payment window is shown. PRO prevents duplicate Revolut Pay buttons on the cart page and adds Revolut's promotional banner to the order received page.

### Is Revolut Gateway for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.0.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.0.2.

### When does Lite hide the place order button with Revolut?

Lite hides the place order button when Revolut Pay or the combined Revolut payment request method is selected. PRO also hides it for the separate Apple Pay and Google Pay methods added in Revolut 5.0.8.

### Does PRO change Revolut's payment script at checkout?

No. The checkout page keeps Revolut's own payment script. PRO replaces Revolut scripts only on the PRO cart page and the PRO order received page.

### Do I need to turn on the Revolut Gateway for WooCommerce compatibility code?

No. It loads automatically when Revolut Gateway for WooCommerce is active.

### When is the warning shown when leaving the page restored after a Revolut payment?

When a Revolut payment window appears, Lite pauses checkout updates and disables the warning shown when leaving the page. Checkout updates resume when the payment window itself is removed. Selecting a payment method restores the warning shown when leaving the page.
