---
title: "Side Cart WooCommerce and Premium with Fluid Checkout PRO"
description: "See how Fluid Checkout PRO works with Side Cart WooCommerce and Woocommerce Side Cart Premium by XootiX, including cart buttons and the side cart drawer."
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
        "text": "It requires Fluid Checkout PRO. The compatibility code for Side Cart WooCommerce is available since PRO 5.1.0, and the compatibility code for Woocommerce Side Cart Premium is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for either edition."
      }
    },
    {
      "@type": "Question",
      "name": "What happens when the PRO side cart is off?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO does not remove the Side Cart WooCommerce or Woocommerce Side Cart Premium drawer or its styles and scripts. The PRO side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does this page cover the Premium side cart plugin from XootiX?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. This page covers both Side Cart WooCommerce and Woocommerce Side Cart Premium by XootiX. Both have compatibility code in PRO."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Side Cart WooCommerce compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Side Cart WooCommerce or Woocommerce Side Cart Premium is active and PRO is installed. PRO replaces the XootiX drawer only when the PRO side cart is enabled, which is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Do the PRO side cart and the Side Cart WooCommerce drawer work together?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than combining the two drawers. Features specific to the Side Cart WooCommerce drawer are not transferred. The cart buttons added by Side Cart WooCommerce remain and open the PRO side cart. When the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO change the shipping calculator in Woocommerce Side Cart Premium?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the PRO side cart is off and the Premium side cart is set to show its shipping calculator (the \"Shipping Calculator\" checkbox under WP Admin > Side Cart > \"General\" > \"Side Cart Footer\" > \"Show\", on by default), PRO loads Fluid Checkout settings, fonts and scripts for that calculator. If PRO Address book is enabled and the customer is logged in, PRO also loads the PRO Address book assets. PRO Address book is off by default. This requires a cart that needs shipping and enabled WooCommerce shipping calculation. The PRO side cart is off by default. When the PRO side cart is enabled, it replaces the Woocommerce Side Cart Premium drawer."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Side Cart WooCommerce

Fluid Checkout PRO has compatibility code for Side Cart WooCommerce and Woocommerce Side Cart Premium by XootiX. The compatibility code for Side Cart WooCommerce is available since PRO 5.1.0, and the compatibility code for Woocommerce Side Cart Premium is available since PRO 5.0.0. When the Fluid Checkout PRO side cart is enabled, the cart buttons added by Side Cart WooCommerce open the Fluid Checkout side cart. Fluid Checkout PRO removes the Side Cart WooCommerce drawer and stops loading its styles and scripts while its own side cart is enabled. Fluid Checkout Lite has no compatibility code for Side Cart WooCommerce or Woocommerce Side Cart Premium. PRO has its own side cart, which is off by default.

We recommend that you check the side cart on a staging site before going live, with the XootiX edition you use. The PRO side cart is off by default. With the PRO side cart off, check that the XootiX drawer still opens and, for Premium, check its shipping calculator. With the PRO side cart on, check that the XootiX cart buttons open the PRO side cart, and complete a test order.

## Compatibility with Side Cart WooCommerce

This compatibility code requires PRO. It loads automatically when Side Cart WooCommerce or Woocommerce Side Cart Premium is active. It replaces the XootiX drawer only when the PRO side cart is enabled. The PRO side cart is off by default.

- Cart buttons: PRO keeps the cart buttons that Side Cart WooCommerce adds with its shortcode and in navigation menus. These buttons open the PRO side cart.
- Drawer: when the PRO side cart is enabled, PRO removes the Side Cart WooCommerce drawer from the page.
- Styles and scripts: when the PRO side cart is enabled, PRO stops loading the Side Cart WooCommerce styles and scripts.
- PRO side cart off: when the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts.

This page covers both editions by XootiX: Side Cart WooCommerce, the free edition, and Woocommerce Side Cart Premium.

The cart button and drawer changes in this section also apply to Woocommerce Side Cart Premium.

For more about the PRO side cart, see [PRO side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Site page with the PRO side cart opened from the Side Cart WooCommerce cart button.](./img/side-cart-woocommerce-pro-side-cart.webp)

![Navigation menu showing the Side Cart WooCommerce cart button, with its subtotal and item count, while the PRO side cart is active.](./img/side-cart-woocommerce-menu-icon.webp)

## Woocommerce Side Cart Premium

The compatibility code for Woocommerce Side Cart Premium requires PRO and works in the same way as for the free edition. When the PRO side cart is enabled, PRO removes the Woocommerce Side Cart Premium drawer, including the placement used by the Divi builder fix. It also stops loading the Premium side cart fonts, styles and scripts, including its LightSlider style and script. The Premium plugin's cart buttons, such as those added by its shortcode, open the PRO side cart.

When the PRO side cart is off and the Premium side cart is set to show its shipping calculator (the "Shipping Calculator" checkbox under WP Admin > Side Cart > "General" > "Side Cart Footer" > "Show", on by default), PRO loads Fluid Checkout settings, fonts and scripts for that calculator. If PRO Address book is enabled and the customer is logged in, PRO also loads the PRO Address book assets. PRO Address book is off by default. This requires a cart that needs shipping and enabled WooCommerce shipping calculation. The PRO side cart is off by default.

![PRO side cart opened from a Woocommerce Side Cart Premium cart button.](./img/premium-pro-side-cart.webp)

![Woocommerce Side Cart Premium drawer with its shipping calculator, when the PRO side cart is off.](./img/premium-drawer-shipping-calculator.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Side Cart WooCommerce | None | Yes, since 5.1.0 |
| Compatibility code for Woocommerce Side Cart Premium | None | Yes, since 5.0.0 |
| Side Cart WooCommerce cart buttons open the PRO side cart | No | Yes, when the PRO side cart is enabled. The PRO side cart is off by default. |
| Side Cart WooCommerce drawer hidden | No | Yes, when the PRO side cart is enabled |
| Woocommerce Side Cart Premium drawer hidden | No | Yes, when the PRO side cart is enabled. The PRO side cart is off by default. |
| Woocommerce Side Cart Premium shipping calculator | No | Loads Fluid Checkout settings, fonts and scripts when the PRO side cart is off and the Premium side cart's "Shipping Calculator" checkbox is enabled. Also loads the PRO Address book assets only when PRO Address book is enabled and the customer is logged in. The PRO side cart and PRO Address book are off by default. |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Side Cart WooCommerce or Woocommerce Side Cart Premium is active and PRO is installed.

PRO replaces the XootiX drawer when the PRO side cart is enabled. In WP Admin > Fluid Checkout > Settings, under "Cart" > "Side cart", the checkbox "Enable the side cart drawer" is off by default.

## Known issues

- Lite: Lite has no compatibility code for Side Cart WooCommerce or Woocommerce Side Cart Premium.
- PRO side cart off: PRO replaces the XootiX drawer only when the PRO side cart is enabled. The PRO side cart is off by default.
- Premium drawer: PRO removes the Woocommerce Side Cart Premium drawer, styles and scripts only when the PRO side cart is enabled. Otherwise, the Premium drawer remains. The PRO side cart is off by default.
- Drawer replacement: when the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than working alongside it. PRO removes that drawer and stops loading its styles and scripts, while the cart buttons added by Side Cart WooCommerce open the PRO side cart. Features specific to the Side Cart WooCommerce drawer are not transferred.
- Plugin folder: the compatibility code for each edition loads only when the plugin folder keeps its original name, `side-cart-woocommerce` for Side Cart WooCommerce or `woocommerce-side-cart-premium` for Woocommerce Side Cart Premium.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Side Cart WooCommerce?

When the PRO side cart is enabled, PRO removes the Side Cart WooCommerce drawer and stops loading its styles and scripts. The cart buttons added by Side Cart WooCommerce open the PRO side cart. The PRO side cart is off by default.

### Is Side Cart WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO. The compatibility code for Side Cart WooCommerce is available since PRO 5.1.0, and the compatibility code for Woocommerce Side Cart Premium is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for either edition.

### What happens when the PRO side cart is off?

PRO does not remove the Side Cart WooCommerce or Woocommerce Side Cart Premium drawer or its styles and scripts. The PRO side cart is off by default.

### Does this page cover the Premium side cart plugin from XootiX?

Yes. This page covers both Side Cart WooCommerce and Woocommerce Side Cart Premium by XootiX. Both have compatibility code in PRO.

### Do I need to turn on the Side Cart WooCommerce compatibility code?

No. It loads automatically when Side Cart WooCommerce or Woocommerce Side Cart Premium is active and PRO is installed. PRO replaces the XootiX drawer only when the PRO side cart is enabled, which is off by default.

### Do the PRO side cart and the Side Cart WooCommerce drawer work together?

When the PRO side cart is enabled, it replaces the Side Cart WooCommerce drawer rather than combining the two drawers. Features specific to the Side Cart WooCommerce drawer are not transferred. The cart buttons added by Side Cart WooCommerce remain and open the PRO side cart. When the PRO side cart is off, PRO does not remove the Side Cart WooCommerce drawer or its styles and scripts. The PRO side cart is off by default.

### Does PRO change the shipping calculator in Woocommerce Side Cart Premium?

When the PRO side cart is off and the Premium side cart is set to show its shipping calculator (the "Shipping Calculator" checkbox under WP Admin > Side Cart > "General" > "Side Cart Footer" > "Show", on by default), PRO loads Fluid Checkout settings, fonts and scripts for that calculator. If PRO Address book is enabled and the customer is logged in, PRO also loads the PRO Address book assets. PRO Address book is off by default. This requires a cart that needs shipping and enabled WooCommerce shipping calculation. The PRO side cart is off by default. When the PRO side cart is enabled, it replaces the Woocommerce Side Cart Premium drawer.
