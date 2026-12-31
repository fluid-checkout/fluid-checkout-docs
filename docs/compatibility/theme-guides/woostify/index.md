---
title: "Woostify Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Woostify. See how Lite adjusts checkout fields, and what PRO adds for the cart. The PRO side cart is off by default."
sidebar_label: "Woostify"
slug: /themes/woostify
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Woostify theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Woostify since Lite 1.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Woostify since PRO 1.5.0."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off."
      }
    },
    {
      "@type": "Question",
      "name": "Where does the checkout field accent color come from with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite uses the theme's button background color as the field accent, with a dark grey fallback."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's shopping bag button open the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the side cart on, the theme's shopping bag button opens the side cart, and the theme's own cart panel is hidden. The PRO side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Are there dedicated styles for the order details or order pay pages with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no dedicated styles for order details or order pay with this theme."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Woostify Theme for WooCommerce

Fluid Checkout has compatibility code for the Woostify theme, available since Lite 1.5.0. Fluid Checkout adjusts checkout fields to Woostify and uses the theme's button color as the accent. Fluid Checkout PRO adds changes for the cart page and connects Woostify's shopping bag button to the PRO side cart. The PRO side cart is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Form fields (Lite):

- Lite sets the checkout field height, left padding, corners and border color, and adjusts the spacing of the password validation check mark.
- Lite uses the theme's button background color as the field accent, with a dark grey fallback.

Checkout styles (Lite): the styles align the shipping cost in the order summary to the end of the row, and position the clear button of Select2 dropdowns.

Lite changes fields and a few checkout styles only. It does not add a theme container or a sticky header change.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active.](./img/woostify-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Form fields and checkout styles | Yes | Same, PRO includes all Lite features |
| Scripts and cart item controls | No dedicated changes | On the checkout and the optimized cart page, adjusts the theme's script dependencies, removes the theme's customized remove link, and uses the plugin's quantity controls |
| Cart page | No dedicated cart changes | Adjusts cart width, product thumbnails, coupon position, mobile text alignment and the update cart button. Hides the theme's quantity buttons and styles the remove link |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. When it is on, the theme's shopping bag button opens the side cart, and the theme's own cart panel is hidden |
| Order details and order pay | No dedicated styles | No dedicated styles |

## Cart page and side cart in PRO

On the checkout and the optimized cart page, PRO adjusts the dependencies of the theme's WooCommerce script. It removes the theme's customized remove link, and unloads the theme's quantity button script so Fluid Checkout's controls are used.

On the cart page, PRO adjusts the cart width, product thumbnails, coupon position, mobile text alignment and the update cart button. PRO hides the theme's quantity buttons and styles the remove link. These cart page changes apply when "Enable cart page optimizations" is on.

The side cart is a PRO feature and is off by default. Its setting, "Enable the side cart drawer", is in WP Admin > Fluid Checkout > Settings > "Cart" > "Side cart".

When the PRO side cart is on, the theme's shopping bag button opens the side cart, and the theme's own cart panel is hidden. PRO applies the same cart item and quantity changes to the side cart, and keeps the theme's quantity script on single product pages.

For more about these features, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/) and [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Optimized cart page with the theme active, with PRO.](./img/woostify-pro-cart-page.webp)

![Side cart opened from the theme's shopping bag button, with PRO.](./img/woostify-pro-side-cart.webp)

## Recommended settings

No setting is specific to this theme. The compatibility code loads automatically.

These settings in WP Admin > Fluid Checkout > Settings control the PRO features for these pages:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Cart" > "Side cart" | "Enable the side cart drawer" | Off |

## Known issues

- Side cart: the PRO side cart is off by default. If you turn it on, check that the theme's shopping bag button opens the side cart on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Woostify theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Woostify since Lite 1.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Woostify since PRO 1.5.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Where does the checkout field accent color come from with this theme?

Lite uses the theme's button background color as the field accent, with a dark grey fallback.

### Does the theme's shopping bag button open the side cart?

With PRO and the side cart on, the theme's shopping bag button opens the side cart, and the theme's own cart panel is hidden. The PRO side cart is off by default.

### Are there dedicated styles for the order details or order pay pages with this theme?

No. There are no dedicated styles for order details or order pay with this theme.
