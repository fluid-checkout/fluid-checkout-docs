---
title: "TI WooCommerce Wishlist Premium and Fluid Checkout"
description: "Fluid Checkout has compatibility code for TI WooCommerce Wishlist Premium. See how PRO shows wishlist buttons on the cart and wishlist references at checkout."
sidebar_label: "TI WooCommerce Wishlist Premium"
slug: /plugins/ti-wishlist-premium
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
        "name": "Is compatibility with TI WooCommerce Wishlist Premium included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for TI WooCommerce Wishlist Premium since Lite 3.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for TI WooCommerce Wishlist Premium since PRO 2.0.3."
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
        "name": "How do I show wishlist references at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on WP Admin > Fluid Checkout > Settings > \"Checkout\" > \"Cart items\" > \"Enable editing cart items at checkout\", which is off by default. Also make sure \"Show on checkout\" is on in the wishlist plugin's general settings under \"Wishlist References on Cart, Checkout, Order\". That option is on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the save to wishlist button on the cart?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the PRO cart, PRO places it with the cart item actions when \"Enable cart page optimizations\" and the wishlist plugin's \"Show button for Cart Items\" are on. Both are on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover the free edition of this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. This compatibility code covers only the Premium edition."
        }
      },
      {
        "@type": "Question",
        "name": "Where can I change the label of the wishlist reference?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Use the \"Reference label\" setting in the wishlist plugin, under its general settings > \"Wishlist References on Cart, Checkout, Order\". The default is \"From wishlist:\"."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with TI WooCommerce Wishlist Premium

Fluid Checkout has compatibility code for TI WooCommerce Wishlist Premium by TemplateInvaders, available since Lite 3.0.3. Lite adjusts the markup of the wishlist reference. Fluid Checkout PRO shows TI WooCommerce Wishlist Premium buttons with the cart item actions and wishlist references in the checkout order summary. Wishlist references at checkout require "Enable editing cart items at checkout" in PRO, which is off by default.

We recommend that you check the cart and checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Wishlist reference (Lite): Lite marks the paragraph containing the wishlist plugin's reference text as a cart item element.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Wishlist reference markup | Yes | Same, PRO includes all Lite features |
| Cart item buttons | No dedicated compatibility code | Places the save to wishlist button of each cart item with the cart item actions |
| Cart cross sells | No dedicated compatibility code | Adds the add to wishlist button to cross sell products on the cart |
| Wishlist reference at checkout | No dedicated compatibility code | Shows a link to the wishlist from which the item was added, when both required settings are on |

## Wishlist buttons and references in PRO

When "Enable cart page optimizations" is on, PRO moves the wishlist plugin's save to wishlist button for each cart item from the item subtotal to the cart item actions. The button appears when "Show button for Cart Items" is on in the wishlist plugin. The moved button appears only on the cart page and when the cart updates.

![PRO cart with save to wishlist buttons under cart items.](./img/pro-cart-wishlist-buttons.webp)

On the PRO cart, when "Enable cart page optimizations" is on, PRO also adds the wishlist plugin's add to wishlist button to the actions of cross sell products. PRO adjusts the padding and spacing of wishlist buttons in the cart item actions.

![PRO cart cross sells with wishlist buttons.](./img/pro-cart-cross-sell-wishlist.webp)

At checkout, PRO shows a link to the wishlist from which the item was added in the order summary item details. This requires both of the following:

- "Enable editing cart items at checkout" is on. It is off by default.
- "Show on checkout" is on in the wishlist plugin. It is on by default.

![PRO checkout order summary with a wishlist reference.](./img/pro-checkout-wishlist-reference.webp)

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Checkout" > "Cart items" | "Enable editing cart items at checkout" | Off |

These settings are in the wishlist plugin:

| Settings section | Setting | Default |
|---|---|---|
| Wishlist plugin add to wishlist settings > "Cart page Button Settings" | "Show button for Cart Items" | On |
| Wishlist plugin general settings > "Wishlist References on Cart, Checkout, Order" | "Show on checkout" | On |
| Wishlist plugin general settings > "Wishlist References on Cart, Checkout, Order" | "Reference label" | "From wishlist:" |

Before going live: on a staging site, add a product to a wishlist and then to the cart. Check the wishlist buttons on the cart items and cross sells, and check the wishlist reference at checkout. Update the cart quantities and check the wishlist buttons again. If you want wishlist references at checkout, turn on "Enable editing cart items at checkout" for that check.

## Known issues

- Free edition: this compatibility code covers only the Premium edition of the wishlist plugin. There is no compatibility code for the free TI WooCommerce Wishlist plugin. Check which edition is installed, and check the cart and checkout on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `ti-woocommerce-wishlist-premium`. Check the plugin folder and the cart on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with TI WooCommerce Wishlist Premium included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for TI WooCommerce Wishlist Premium since Lite 3.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for TI WooCommerce Wishlist Premium since PRO 2.0.3.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### How do I show wishlist references at checkout?

Turn on WP Admin > Fluid Checkout > Settings > "Checkout" > "Cart items" > "Enable editing cart items at checkout", which is off by default. Also make sure "Show on checkout" is on in the wishlist plugin's general settings under "Wishlist References on Cart, Checkout, Order". That option is on by default.

### Where is the save to wishlist button on the cart?

On the PRO cart, PRO places it with the cart item actions when "Enable cart page optimizations" and the wishlist plugin's "Show button for Cart Items" are on. Both are on by default.

### Does this compatibility code cover the free edition of this plugin?

No. This compatibility code covers only the Premium edition.

### Where can I change the label of the wishlist reference?

Use the "Reference label" setting in the wishlist plugin, under its general settings > "Wishlist References on Cart, Checkout, Order". The default is "From wishlist:".
