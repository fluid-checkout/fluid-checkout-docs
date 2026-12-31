---
title: "Side Cart WooCommerce Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Side Cart WooCommerce by XootiX. See how the Side Cart WooCommerce cart buttons open the PRO side cart."
sidebar_label: "Side Cart WooCommerce"
slug: /plugins/side-cart-woocommerce
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Side Cart WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the PRO side cart is enabled, PRO removes the Side Cart WooCommerce drawer and stops loading its styles and scripts. The cart buttons added by Side Cart WooCommerce open the PRO side cart. The PRO side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Is Side Cart WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It requires Fluid Checkout PRO and is available since PRO 5.1.0. Fluid Checkout Lite has no compatibility code for Side Cart WooCommerce."
      }
    },
    {
      "@type": "Question",
      "name": "What happens when the PRO side cart is off?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does this page cover the Premium side cart plugin from XootiX?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. This page covers Side Cart WooCommerce by XootiX. The separate WooCommerce Side Cart Premium plugin has its own compatibility code in PRO."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Side Cart WooCommerce compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Side Cart WooCommerce is active and PRO is installed. The visible changes apply only when the PRO side cart is enabled, which is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Do the PRO side cart and the Side Cart WooCommerce drawer work together?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than combining the two drawers. Features specific to the Side Cart WooCommerce drawer are not transferred. The cart buttons added by Side Cart WooCommerce remain and open the PRO side cart. When the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Side Cart WooCommerce

Fluid Checkout PRO has compatibility code for Side Cart WooCommerce by XootiX, available since PRO 5.1.0. When the Fluid Checkout PRO side cart is enabled, the cart buttons added by Side Cart WooCommerce open the Fluid Checkout side cart. Fluid Checkout PRO removes the Side Cart WooCommerce drawer and stops loading its styles and scripts while its own side cart is enabled. Fluid Checkout Lite has no compatibility code for Side Cart WooCommerce. PRO has its own side cart, which is off by default.

We recommend that you check the side cart on a staging site before going live.

## Compatibility with Side Cart WooCommerce

This compatibility code requires PRO. It loads automatically when Side Cart WooCommerce is active. It changes what customers see only when the PRO side cart is enabled. The PRO side cart is off by default.

- Cart buttons: PRO keeps the cart buttons that Side Cart WooCommerce adds with its shortcode and in navigation menus. These buttons open the PRO side cart.
- Drawer: when the PRO side cart is enabled, PRO removes the Side Cart WooCommerce drawer from the page.
- Styles and scripts: when the PRO side cart is enabled, PRO stops loading the Side Cart WooCommerce styles and scripts.
- PRO side cart off: when the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts.

This page covers Side Cart WooCommerce by XootiX. The separate WooCommerce Side Cart Premium plugin from XootiX has its own compatibility code in PRO.

For more about the PRO side cart, see [PRO side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Site page with the PRO side cart opened from the Side Cart WooCommerce cart button.](./img/side-cart-woocommerce-pro-side-cart.webp)

![Navigation menu showing the Side Cart WooCommerce cart button, with its subtotal and item count, while the PRO side cart is active.](./img/side-cart-woocommerce-menu-icon.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Side Cart WooCommerce | None | Yes, since 5.1.0 |
| Side Cart WooCommerce cart buttons open the PRO side cart | No | Yes, when the PRO side cart is enabled. The PRO side cart is off by default. |
| Side Cart WooCommerce drawer hidden | No | Yes, when the PRO side cart is enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Side Cart WooCommerce is active and PRO is installed.

The compatibility code takes effect when the PRO side cart is enabled. In WP Admin > Fluid Checkout > Settings, under "Cart" > "Side cart", the checkbox "Enable the side cart drawer" is off by default.

## Known issues

- Lite: Lite has no compatibility code for Side Cart WooCommerce.
- PRO side cart off: the compatibility code changes what customers see only when the PRO side cart is enabled. The PRO side cart is off by default.
- Drawer replacement: when the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than working alongside it. PRO removes that drawer and stops loading its styles and scripts, while the cart buttons added by Side Cart WooCommerce open the PRO side cart. Features specific to the Side Cart WooCommerce drawer are not transferred.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `side-cart-woocommerce` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Side Cart WooCommerce?

When the PRO side cart is enabled, PRO removes the Side Cart WooCommerce drawer and stops loading its styles and scripts. The cart buttons added by Side Cart WooCommerce open the PRO side cart. The PRO side cart is off by default.

### Is Side Cart WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 5.1.0. Fluid Checkout Lite has no compatibility code for Side Cart WooCommerce.

### What happens when the PRO side cart is off?

PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default.

### Does this page cover the Premium side cart plugin from XootiX?

No. This page covers Side Cart WooCommerce by XootiX. The separate WooCommerce Side Cart Premium plugin has its own compatibility code in PRO.

### Do I need to turn on the Side Cart WooCommerce compatibility code?

No. It loads automatically when Side Cart WooCommerce is active and PRO is installed. The visible changes apply only when the PRO side cart is enabled, which is off by default.

### Do the PRO side cart and the Side Cart WooCommerce drawer work together?

When the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than combining the two drawers. Features specific to the Side Cart WooCommerce drawer are not transferred. The cart buttons added by Side Cart WooCommerce remain and open the PRO side cart. When the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default.
