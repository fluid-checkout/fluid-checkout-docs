---
title: "Extra Product Options & Add-Ons and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Extra Product Options & Add-Ons for WooCommerce by ThemeComplete. See how it shows extra options and edit links."
sidebar_label: "Extra Product Options"
slug: /plugins/extra-product-options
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
        "name": "What does the compatibility code do for Extra Product Options & Add-Ons for WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It indents associated products in the order summary and styles their quantity text. PRO adds edit links for product options and hides empty labels of extra option details on order pages."
        }
      },
      {
        "@type": "Question",
        "name": "Is Extra Product Options & Add-Ons for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.5.2. Fluid Checkout PRO adds its own compatibility code since PRO 1.8.2, including links to edit product options."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the link to edit product options?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, the edit link is in the PRO cart item actions. It uses the text configured in Extra Product Options, or \"Edit options\". Associated products and some chained and composite items have no edit link."
        }
      },
      {
        "@type": "Question",
        "name": "Why are quantity fields missing for products with extra options?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "In version 5.1.1, when Extra Product Options uses the advanced or link display, quantity fields are missing for products with extra options on the PRO cart and the PRO side cart. The PRO side cart is off by default. Check the quantity fields on a staging site before going live."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Extra Product Options & Add-Ons for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Extra Product Options & Add-Ons for WooCommerce is active."
        }
      },
      {
        "@type": "Question",
        "name": "How do customers edit product options at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, turn on \"Enable editing cart items at checkout\" in WP Admin > Fluid Checkout > Settings, under \"Checkout\" > \"Cart items\". It is off by default. When it is enabled, the edit links at checkout load even if cart optimizations are disabled."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Extra Product Options & Add-Ons for WooCommerce

Fluid Checkout has compatibility code for Extra Product Options & Add-Ons for WooCommerce by ThemeComplete, available since Lite 2.5.2. Fluid Checkout styles associated products in the order summary. Fluid Checkout PRO includes the same compatibility code and adds links to edit product options.

We recommend that you check products with extra options in the cart and at checkout on a staging site before going live. With PRO, check each display format used by Extra Product Options, including advanced and link display, and use the edit links from the cart and, if enabled, from checkout. Then place a test order and check the order received page. If you use a version of Extra Product Options older than 7.x, check its cart on staging.

## Compatibility with Extra Product Options & Add-Ons for WooCommerce

The compatibility code loads automatically when Extra Product Options & Add-Ons for WooCommerce is active.

- Associated products: Lite indents associated products in the order summary and styles their quantity text. On the PRO cart, associated products show either a quantity field or a fixed quantity, according to the product option limits.
- Edit options link: PRO moves the edit link from Extra Product Options into the PRO cart item actions. The link uses the text configured in Extra Product Options, or "Edit options". No edit link is shown for associated products or some chained and composite items.
- Cart display of options: when Extra Product Options 7.x uses the advanced or link display, PRO uses the normal display of options on the cart and checkout.
- Order details: PRO hides empty labels of extra option details on the order received, view order and order pay pages.
- Cart and checkout detection: Lite tells Extra Product Options when the current request is a cart or checkout page, or an update of one of these pages.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout order summary with a product that has extra options.](./img/extra-product-options-checkout.webp)

![PRO order received page showing the product options.](./img/extra-product-options-order-received.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Extra Product Options & Add-Ons for WooCommerce | Yes, since 2.5.2 | Included from Lite; additional PRO code since 1.8.2 |
| Associated products in the order summary | Yes | Included from Lite |
| Edit options link | No | Yes |
| Empty labels hidden on order pages | No | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Extra Product Options & Add-Ons for WooCommerce is active.

These PRO settings apply to the cart and order pages. They are in WP Admin > Fluid Checkout > Settings:
- "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.
- "Checkout" > "Cart items" > "Enable editing cart items at checkout": off by default.

## Known issues

- Quantity fields: in version 5.1.1, when Extra Product Options uses the advanced or link display, quantity fields are missing for products with extra options on the PRO cart and the PRO side cart. The PRO side cart is off by default. Check the quantity fields on a staging site before going live.
- Edit links in the cart: with PRO cart optimizations enabled, the edit links in the cart also require the associated products component of Extra Product Options to load. If cart optimizations are disabled, the edit links at checkout still load when "Enable editing cart items at checkout" is on.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-tm-extra-product-options`.
- Associated products: with Extra Product Options 7.5.7.1 and Fluid Checkout PRO, the icon before an associated product in the cart can appear as an empty box. On the order received page, the quantity and price of associated products may not align with those of the main product. Check the cart and order received page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Extra Product Options & Add-Ons for WooCommerce?

It indents associated products in the order summary and styles their quantity text. PRO adds edit links for product options and hides empty labels of extra option details on order pages.

### Is Extra Product Options & Add-Ons for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.5.2. Fluid Checkout PRO adds its own compatibility code since PRO 1.8.2, including links to edit product options.

### Where is the link to edit product options?

With PRO, the edit link is in the PRO cart item actions. It uses the text configured in Extra Product Options, or "Edit options". Associated products and some chained and composite items have no edit link.

### Why are quantity fields missing for products with extra options?

In version 5.1.1, when Extra Product Options uses the advanced or link display, quantity fields are missing for products with extra options on the PRO cart and the PRO side cart. The PRO side cart is off by default. Check the quantity fields on a staging site before going live.

### Do I need to turn on the Extra Product Options & Add-Ons for WooCommerce compatibility code?

No. It loads automatically when Extra Product Options & Add-Ons for WooCommerce is active.

### How do customers edit product options at checkout?

With PRO, turn on "Enable editing cart items at checkout" in WP Admin > Fluid Checkout > Settings, under "Checkout" > "Cart items". It is off by default. When it is enabled, the edit links at checkout load even if cart optimizations are disabled.
