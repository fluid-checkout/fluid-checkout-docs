---
title: "WooCommerce Fast Cart Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WooCommerce Fast Cart. See how Lite handles its checkout and how PRO works with its drawer and the PRO side cart."
sidebar_label: "WooCommerce Fast Cart"
slug: /plugins/fast-cart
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
        "name": "Is compatibility with WooCommerce Fast Cart included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for WooCommerce Fast Cart since Lite 3.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WooCommerce Fast Cart since PRO 5.1.0."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "How do I keep using WooCommerce Fast Cart's own drawer with PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Leave the PRO side cart off. It is off by default, under WP Admin > Fluid Checkout > Settings > \"Cart\" > \"Side cart\" > \"Enable the side cart drawer\". While it is off, PRO leaves WooCommerce Fast Cart's frontend scripts, styles and buttons unchanged."
        }
      },
      {
        "@type": "Question",
        "name": "What happens when the PRO side cart is on?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The PRO side cart is off by default. When it is on, it replaces WooCommerce Fast Cart's drawer, and WooCommerce Fast Cart's open cart buttons open the PRO side cart. WooCommerce Fast Cart also stops opening after a product is added to the cart, when its templates are found."
        }
      },
      {
        "@type": "Question",
        "name": "Does Lite change WooCommerce Fast Cart's checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite turns off its own checkout page template inside WooCommerce Fast Cart's checkout when the page address contains wfc-checkout=true. It also removes the classes of the main content section."
        }
      },
      {
        "@type": "Question",
        "name": "Does Lite change the WooCommerce Fast Cart drawer?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite has no dedicated compatibility code for the WooCommerce Fast Cart drawer. The changes to the drawer require PRO."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Fast Cart

Fluid Checkout has compatibility code for WooCommerce Fast Cart by Barn2 Plugins, available since Lite 3.1.0. Inside the WooCommerce Fast Cart checkout, Lite turns off its own checkout page template. Fluid Checkout PRO turns off its cart page template for the WooCommerce Fast Cart drawer. When the PRO side cart is enabled, which is off by default, the PRO side cart replaces that drawer.

We recommend that you check the cart and checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Checkout (Lite): when the page address contains `wfc-checkout=true`, Lite turns off its own checkout page template and removes the classes of the main content section.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). [Side Cart WooCommerce compatibility](https://docs.fluidcheckout.com/compatibility/plugins/side-cart-woocommerce/) covers a different cart plugin.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| WooCommerce Fast Cart checkout | Turns off its own checkout page template inside WooCommerce Fast Cart's checkout | Same, PRO includes all Lite features |
| WooCommerce Fast Cart drawer | No dedicated compatibility code | Turns off the PRO cart page template so WooCommerce Fast Cart can display its own drawer |
| PRO side cart | No dedicated compatibility code | The PRO side cart is off by default. When it is on, the PRO side cart replaces WooCommerce Fast Cart's drawer |

## Cart drawer and PRO side cart

WooCommerce Fast Cart loads its drawer through the cart page. When the request contains `wfc-cart`, PRO turns off its cart page template so WooCommerce Fast Cart can display its own drawer.

The PRO side cart is off by default. While it is off, PRO leaves WooCommerce Fast Cart's frontend scripts, styles and buttons unchanged. When the PRO side cart is on, PRO makes these changes:

- Stops WooCommerce Fast Cart from loading its frontend scripts and styles
- Removes WooCommerce Fast Cart's floating button that opens its cart
- Stops WooCommerce Fast Cart from opening after a product is added to the cart
- Makes WooCommerce Fast Cart's open cart buttons open the PRO side cart

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

This PRO setting is in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Side cart" | "Enable the side cart drawer" | Off |

Before going live: on a staging site, add a product to the cart, open WooCommerce Fast Cart's drawer and complete a test order through WooCommerce Fast Cart's checkout. With PRO, first repeat these checks with the PRO side cart off, which is the default. The PRO side cart is off by default. Turn it on and check that the cart buttons open the PRO side cart. On the live site, use the same setting and check which cart customers see.

## Known issues

- PRO side cart: the PRO side cart is off by default. When it is on, it replaces WooCommerce Fast Cart's drawer, and WooCommerce Fast Cart does not load its frontend scripts and styles. Check which cart drawer customers see on a staging site before going live.
- Floating button: the PRO side cart is off by default. When it is on, PRO removes WooCommerce Fast Cart's floating button and stops WooCommerce Fast Cart from opening after a product is added, but only when PRO finds WooCommerce Fast Cart's templates. Check adding a product and opening the cart on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-fast-cart`. Check the plugin folder, the cart and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with WooCommerce Fast Cart included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for WooCommerce Fast Cart since Lite 3.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WooCommerce Fast Cart since PRO 5.1.0.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### How do I keep using WooCommerce Fast Cart's own drawer with PRO?

Leave the PRO side cart off. It is off by default, under WP Admin > Fluid Checkout > Settings > "Cart" > "Side cart" > "Enable the side cart drawer". While it is off, PRO leaves WooCommerce Fast Cart's frontend scripts, styles and buttons unchanged.

### What happens when the PRO side cart is on?

The PRO side cart is off by default. When it is on, it replaces WooCommerce Fast Cart's drawer, and WooCommerce Fast Cart's open cart buttons open the PRO side cart. WooCommerce Fast Cart also stops opening after a product is added to the cart, when its templates are found.

### Does Lite change WooCommerce Fast Cart's checkout?

Yes. Lite turns off its own checkout page template inside WooCommerce Fast Cart's checkout when the page address contains wfc-checkout=true. It also removes the classes of the main content section.

### Does Lite change the WooCommerce Fast Cart drawer?

No. Lite has no dedicated compatibility code for the WooCommerce Fast Cart drawer. The changes to the drawer require PRO.
