---
title: "Additional Terms for WooCommerce and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Additional Terms Lite for WooCommerce and Woo Additional Terms (PRO). See how checked boxes are kept at checkout."
sidebar_label: "Additional Terms"
slug: /plugins/woo-additional-terms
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
        "name": "Is Additional Terms Lite for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.3.4. Fluid Checkout PRO includes the same compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "What happens to additional terms checkboxes when the checkout updates?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite and PRO save the checked state of the additional terms checkboxes before the checkout updates and restore the checkboxes that were checked."
        }
      },
      {
        "@type": "Question",
        "name": "Does a checkbox that was unchecked become checked after a checkout update?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. A checkbox is restored only if it was checked before the checkout update."
        }
      },
      {
        "@type": "Question",
        "name": "Which editions of the additional terms plugin are covered?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The compatibility code covers both Additional Terms Lite for WooCommerce and Woo Additional Terms (PRO), since Lite 2.3.4. PRO includes the same compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Additional Terms Lite for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Additional Terms Lite for WooCommerce or Woo Additional Terms (PRO) is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Additional Terms Lite for WooCommerce

Fluid Checkout has compatibility code for Additional Terms Lite for WooCommerce by MyPreview, available since Lite 2.3.4. Fluid Checkout keeps the checked state of the additional terms checkboxes when the checkout updates. The same compatibility applies to Woo Additional Terms (PRO). Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the additional terms checkboxes at checkout on a staging site before going live. Select a checkbox and update the checkout to see that it stays checked.

## Compatibility with Additional Terms Lite for WooCommerce

The compatibility code loads automatically when Additional Terms Lite for WooCommerce or Woo Additional Terms (PRO) is active. The plugin folder must keep one of its original names: `woo-additional-terms` for the free plugin or `woo-additional-terms-pro` for Woo Additional Terms (PRO).

- Additional terms checkboxes: before the checkout updates, Lite saves the checked state of the additional terms checkboxes. After the update, Lite restores the checkboxes that were checked.
- Unchecked boxes: a checkbox is restored only if it was checked before the checkout update.
- Woo Additional Terms (PRO): Lite keeps the checked state of this edition's checkboxes in the same way. For this edition, the compatibility script loads at checkout, but not on the order received or order pay pages.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout terms area with an additional terms checkbox still checked after a checkout update.](./img/woo-additional-terms-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Additional Terms Lite for WooCommerce | Yes, since 2.3.4 | Included from Lite; no dedicated code |
| Additional Terms Lite for WooCommerce checkboxes | Keeps checked boxes checked when the checkout updates | Included from Lite |
| Woo Additional Terms (PRO) checkboxes | Keeps checked boxes checked when the checkout updates | Included from Lite |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Additional Terms Lite for WooCommerce or Woo Additional Terms (PRO) is active.

No other setting controls this compatibility.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Additional Terms Lite for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.3.4. Fluid Checkout PRO includes the same compatibility code.

### What happens to additional terms checkboxes when the checkout updates?

Lite and PRO save the checked state of the additional terms checkboxes before the checkout updates and restore the checkboxes that were checked.

### Does a checkbox that was unchecked become checked after a checkout update?

No. A checkbox is restored only if it was checked before the checkout update.

### Which editions of the additional terms plugin are covered?

The compatibility code covers both Additional Terms Lite for WooCommerce and Woo Additional Terms (PRO), since Lite 2.3.4. PRO includes the same compatibility code.

### Do I need to turn on the Additional Terms Lite for WooCommerce compatibility code?

No. It loads automatically when Additional Terms Lite for WooCommerce or Woo Additional Terms (PRO) is active.
