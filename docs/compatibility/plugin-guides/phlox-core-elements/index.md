---
title: "Phlox Core Elements Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Phlox Core Elements on the cart page. See the theme requirement and how the PRO cart page changes the buttons."
sidebar_label: "Phlox Core Elements"
slug: /plugins/phlox-core-elements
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
        "name": "Is Phlox Core Elements compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.1.5. Fluid Checkout Lite has no compatibility code for Phlox Core Elements."
        }
      },
      {
        "@type": "Question",
        "name": "Which theme does Phlox Core Elements require?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Phlox Core Elements requires the Phlox theme 2.13.0 or later, or the Phlox Pro theme 5.13.0 or later, as the active theme."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO change for Phlox Core Elements on the cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the PRO cart page, PRO stops Phlox Core Elements from adding its AJAX add to cart class and nonce to add to cart buttons in product lists. This requires \"Enable cart page optimizations\", which is on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility also cover the Phlox themes and Auxin Shop?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. This page covers the Phlox Core Elements plugin. The Phlox and Phlox Pro themes are separate products with their own guides, and Auxin Shop is a different plugin with separate compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Phlox Core Elements compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Phlox Core Elements is active and PRO is installed."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Phlox Core Elements

Fluid Checkout PRO has compatibility code for Phlox Core Elements, available since PRO 2.1.5. On the PRO cart page, PRO stops Phlox Core Elements from adding its AJAX add to cart class to add to cart buttons in product lists. Fluid Checkout Lite has no compatibility code for Phlox Core Elements.

We recommend that you check the cross-sell buttons on the PRO cart page on a staging site before going live, with your Phlox or Phlox Pro theme active. Check that the theme version meets the requirement of Phlox Core Elements, and add a cross-sell product to the cart.

## Compatibility with Phlox Core Elements

This compatibility code requires PRO. The compatibility code loads automatically when Phlox Core Elements is active and PRO is installed. The plugin folder must keep its original name, `auxin-elements`.

On WordPress.org, this plugin is listed as "Shortcodes and extra features for Phlox theme".

- Theme requirement: Phlox Core Elements starts only when the active theme is Phlox 2.13.0 or later, or Phlox Pro 5.13.0 or later.
- Cart page add to cart buttons: on the PRO cart page, and when that cart page updates, PRO stops Phlox Core Elements from adding its AJAX add to cart class and nonce to add to cart buttons in product lists, such as the cross-sells. This requires PRO "Enable cart page optimizations", which is on by default.

Phlox Core Elements is a plugin. Phlox and Phlox Pro are separate themes, each with its own guide: [Phlox compatibility](https://docs.fluidcheckout.com/compatibility/themes/phlox/) and [Phlox Pro compatibility](https://docs.fluidcheckout.com/compatibility/themes/phlox-pro/). If you use the Phlox Pro theme, see the Phlox Pro compatibility guide. Auxin Shop is a different plugin with separate compatibility code.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO cart page cross-sells with Phlox Core Elements and a Phlox theme active.](./img/auxin-elements-pro-cart-cross-sells.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Phlox Core Elements | No dedicated code | Yes, since 2.1.5 |
| Add to cart buttons on the cart page | No dedicated code | Stops the plugin from adding its AJAX add to cart class when cart page optimizations are enabled, which is on by default |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Phlox Core Elements is active and PRO is installed.

PRO cart page setting:

- PRO "Enable cart page optimizations": on by default. Required for this compatibility behavior.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Phlox Core Elements compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.1.5. Fluid Checkout Lite has no compatibility code for Phlox Core Elements.

### Which theme does Phlox Core Elements require?

Phlox Core Elements requires the Phlox theme 2.13.0 or later, or the Phlox Pro theme 5.13.0 or later, as the active theme.

### What does PRO change for Phlox Core Elements on the cart page?

On the PRO cart page, PRO stops Phlox Core Elements from adding its AJAX add to cart class and nonce to add to cart buttons in product lists. This requires "Enable cart page optimizations", which is on by default.

### Does this compatibility also cover the Phlox themes and Auxin Shop?

No. This page covers the Phlox Core Elements plugin. The Phlox and Phlox Pro themes are separate products with their own guides, and Auxin Shop is a different plugin with separate compatibility code.

### Do I need to turn on the Phlox Core Elements compatibility code?

No. It loads automatically when Phlox Core Elements is active and PRO is installed.
