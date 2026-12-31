---
title: "Electro Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Electro. See how Lite follows the theme's colors and dark mode, and what PRO adds for the cart and order pay pages."
sidebar_label: "Electro"
slug: /themes/electro
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Electro theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Electro since Lite 1.5.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Electro since PRO 1.8.0."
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
      "name": "Where do the checkout button and field accent colors come from with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Primary buttons and field accents follow the theme's color, which is yellow by default. The plugin also follows the theme's custom primary and text colors. It does not define colors for other color names added through a custom filter."
      }
    },
    {
      "@type": "Question",
      "name": "Does the checkout support the theme's dark mode?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. When the theme is in dark mode, Lite applies its dark mode colors and black fields."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite has a right-to-left stylesheet for this theme. PRO has no separate right-to-left stylesheet for this theme, and loads the normal stylesheet in that case."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO remove the theme's cart checkout action if cart optimizations are off?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. PRO removes the theme's own proceed to checkout action from the cart, even when \"Enable cart page optimizations\" is off. Check the cart on a staging site before going live."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Electro Theme for WooCommerce

Fluid Checkout has compatibility code for the Electro theme by MadrasThemes, available since Lite 1.5.2. Fluid Checkout follows Electro's predefined colors, custom color and dark mode. Fluid Checkout PRO adapts its cart page and order pay page to Electro.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Colors (Lite): primary buttons and field accents follow the theme's color. The default is yellow. The other predefined colors are black, blue, flat blue, gold, green, orange, pink, red and grey. The plugin also follows the theme's custom primary and text colors.

Dark mode (Lite): when the theme is in dark mode, Lite applies its dark mode colors and black fields, and adds a shadow to the login form.

Buttons and checkout layout (Lite):

- The place order button spans the full width and has a bold, rounded style.
- Lite adjusts the checkout section titles and payment methods.
- Lite removes the theme's extra shipping details header and the wrappers the theme adds around the order review. It also stops adding its own container class.

Sticky elements (Lite): when the checkout uses the theme's header and footer, the sticky progress bar and order summary follow the theme's sticky header when that header is active.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and its default yellow color.](./img/electro-checkout-default-yellow.webp)

![Checkout with the theme active in dark mode.](./img/electro-checkout-dark.webp)

![Checkout with the theme active and a custom theme color.](./img/electro-checkout-custom-color.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Colors, dark mode, checkout layout, buttons and sticky elements | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Removes the theme's own proceed to checkout action and gives its own proceed to checkout button a matching rounded style. The cart sidebar follows the theme's sticky header when that header is active |
| Order pay page | No dedicated order pay styles | Adds styles for payment methods and checkout sections on the order pay page |

## Cart page and order pay in PRO

On the cart, PRO removes the theme's own proceed to checkout action and gives its own proceed to checkout button a matching rounded style. PRO removes the theme's action whether or not "Enable cart page optimizations" is on. The cart sidebar follows the theme's sticky header when that header is active.

PRO adds styles for payment methods and checkout sections on the order pay page.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the theme active, with PRO.](./img/electro-pro-cart-page.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

To keep the theme's header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Open "Checkout".
3. Set "Checkout template" to "Theme's header and footer".
4. Save the changes.

Check how the theme's header and footer look on the checkout page on a staging site before going live.

## Recommended settings

No setting is specific to this theme. The compatibility code loads automatically.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Order pay" | "Enable order pay page optimizations" | On |

To keep the theme's header and footer on the checkout page, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

Before going live: On a staging site, check the cart with "Enable cart page optimizations" on and off, and confirm that customers can proceed to checkout in both cases. Check light and dark mode with your chosen color, and check the order pay page.

## Known issues

- Cart checkout action: in version 5.1.1, PRO removes the theme's own proceed to checkout action from the cart, even when "Enable cart page optimizations" is off. Check the cart on a staging site before going live.
- Colors: Lite follows only the ten predefined theme colors and the theme's custom colors. It does not define colors for other color names added through a custom filter. Check the checkout colors on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Electro theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Electro since Lite 1.5.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Electro since PRO 1.8.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Where do the checkout button and field accent colors come from with this theme?

Primary buttons and field accents follow the theme's color, which is yellow by default. The plugin also follows the theme's custom primary and text colors. It does not define colors for other color names added through a custom filter.

### Does the checkout support the theme's dark mode?

Yes. When the theme is in dark mode, Lite applies its dark mode colors and black fields.

### Are there right-to-left styles for this theme?

Lite has a right-to-left stylesheet for this theme. PRO has no separate right-to-left stylesheet for this theme, and loads the normal stylesheet in that case.

### Does PRO remove the theme's cart checkout action if cart optimizations are off?

Yes. PRO removes the theme's own proceed to checkout action from the cart, even when "Enable cart page optimizations" is off. Check the cart on a staging site before going live.
