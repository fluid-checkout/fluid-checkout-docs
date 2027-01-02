---
title: "Free Shipping Label Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Free Shipping Label and Progress Bar for WooCommerce. See how PRO refreshes the free shipping progress bar."
sidebar_label: "Free Shipping Label"
slug: /plugins/free-shipping-label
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
        "name": "Is Free Shipping Label and Progress Bar for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.1.10. Fluid Checkout Lite has no compatibility code for Free Shipping Label and Progress Bar for WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "What does the compatibility code do on the PRO cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the PRO cart page refreshes, PRO replaces the existing Free Shipping Label progress bar with an updated one."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO add a free shipping progress bar if the cart page has none?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO only refreshes a progress bar that is already on the page."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code cover the free shipping bar at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Neither Lite nor PRO has dedicated compatibility code for the Free Shipping Label bar at checkout, in the mini cart or on the product page."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Free Shipping Label and Progress Bar for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Free Shipping Label is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_free-shipping-label controls the PRO compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Free Shipping Label and Progress Bar for WooCommerce

Fluid Checkout PRO has compatibility code for Free Shipping Label and Progress Bar for WooCommerce by Devnet, available since PRO 2.1.10. PRO refreshes the free shipping progress bar when the cart page updates. The Free Shipping Label setting "Enable Progress Bar" is off by default. Fluid Checkout Lite has no compatibility code for Free Shipping Label and Progress Bar for WooCommerce.

We recommend that you use a staging site to check the free shipping progress bar on the PRO cart page before going live. Change a cart quantity and check the progress bar before and after the cart updates.

## Compatibility with Free Shipping Label and Progress Bar for WooCommerce

This compatibility code requires PRO. The compatibility code loads automatically when Free Shipping Label is active and PRO is installed. The plugin folder must keep its original name, `free-shipping-label`.

- Cart page progress bar: when the PRO cart page refreshes, PRO refreshes the Free Shipping Label progress bar and replaces the existing bar with the updated one. PRO does not add a progress bar when the page has none.
- Checkout, mini cart and product page: PRO has no dedicated compatibility code for the Free Shipping Label bar on these pages.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO cart page with the Free Shipping Label progress bar, before changing a cart quantity.](./img/free-shipping-label-pro-cart-before.webp)

![PRO cart page with the refreshed Free Shipping Label progress bar, after changing a cart quantity.](./img/free-shipping-label-pro-cart-after.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Free Shipping Label and Progress Bar for WooCommerce | No dedicated code | Yes, since 2.1.10 |
| Free shipping bar on the cart page | No dedicated code | Refreshes the existing bar when the PRO cart page updates |
| Free shipping bar at checkout, in the mini cart and on product pages | No dedicated code | No dedicated code |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Free Shipping Label is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default. Required for this compatibility behavior.

Free Shipping Label settings:
- "Enable Progress Bar": off by default. When this setting is off, Free Shipping Label does not show an initial cart progress bar, so PRO has no bar to refresh.
- "Logged-in users only": when enabled, Free Shipping Label does not show its labels or progress bar to visitors who are not logged in. Its optional rule for hiding shipping rates when free shipping is available still applies to those visitors.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Free Shipping Label and Progress Bar for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.1.10. Fluid Checkout Lite has no compatibility code for Free Shipping Label and Progress Bar for WooCommerce.

### What does the compatibility code do on the PRO cart page?

When the PRO cart page refreshes, PRO replaces the existing Free Shipping Label progress bar with an updated one.

### Does PRO add a free shipping progress bar if the cart page has none?

No. PRO only refreshes a progress bar that is already on the page.

### Does the compatibility code cover the free shipping bar at checkout?

No. Neither Lite nor PRO has dedicated compatibility code for the Free Shipping Label bar at checkout, in the mini cart or on the product page.

### Do I need to turn on the Free Shipping Label and Progress Bar for WooCommerce compatibility code?

No. It loads automatically when Free Shipping Label is active and PRO is installed.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_pro_enable_compat_plugin_free-shipping-label controls the PRO compatibility code and is enabled by default.
