---
title: "Twenty Twenty-One Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Twenty Twenty-One. See how Lite adjusts checkboxes and radio buttons, and which styles PRO adds for the cart."
sidebar_label: "Twenty Twenty-One"
slug: /themes/twentytwentyone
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
        "name": "Is compatibility with the Twenty Twenty-One theme included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-One since Lite 4.0.4. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-One since PRO 5.1.0."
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
        "name": "What changes for checkboxes with this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "At checkout, Lite overrides the theme's checkbox styles, restores the browser's checkbox appearance and removes the extra check mark the theme draws."
        }
      },
      {
        "@type": "Question",
        "name": "Does the side cart use the theme's button styles?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The PRO side cart is off by default. Its checkout button and cross sell add to cart buttons use the theme's button colors and fonts."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The PRO side cart is off by default and has a right-to-left stylesheet for this theme. Lite has no separate right-to-left stylesheet for this theme, and loads the normal stylesheet in that case."
        }
      },
      {
        "@type": "Question",
        "name": "Can I keep the theme's own checkbox appearance at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "At checkout, Lite overrides the theme's checkbox styles, restores the browser's checkbox appearance and removes the extra check mark the theme draws. There is no admin setting that turns this compatibility on or off."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Twenty Twenty-One Theme for WooCommerce

Fluid Checkout has compatibility code for the Twenty Twenty-One theme by The WordPress Team, available since Lite 4.0.4. Fluid Checkout adjusts checkboxes and shipping and payment method selectors to match Twenty Twenty-One. Fluid Checkout PRO adds matching styles for the cart, order pay page and side cart. The PRO side cart is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkboxes (Lite): at checkout, Lite overrides the theme's checkbox styles, restores the browser's checkbox appearance and removes the extra check mark the theme draws.

Shipping and payment methods (Lite): Lite adjusts the size and position of the shipping method and payment method radio buttons at checkout.

The compatibility code for this theme changes only styles.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). For other default WordPress themes, see [Twenty Twenty-Four compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfour/) and [Twenty Twenty-Five compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfive/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout checkboxes and radio buttons | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart styles | Applies the shipping method radio button styles to the cart |
| Order pay page | No dedicated order pay styles | Applies the checkbox and payment method radio button styles to the order pay page |
| Side cart | No dedicated side cart styles | The PRO side cart is off by default. PRO styles its checkout button and cross sell add to cart buttons with the theme's button colors and fonts |

## Cart page, order pay and side cart in PRO

PRO applies the shipping method radio button styles to the cart. On the order pay page, PRO applies the checkbox and payment method radio button styles.

The PRO side cart is off by default. PRO styles the side cart checkout button and cross sell add to cart buttons with the theme's button colors and fonts, including the hover and active states, and removes link underlines. For more details, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Shipping calculator on the PRO cart page with the theme active.](./img/pro-cart-shipping-calculator.webp)

![The PRO side cart, which is off by default, showing cross sell products with the theme active.](./img/pro-side-cart.webp)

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
| "Cart" > "Side cart" | "Enable the side cart drawer" | Off |
| "Order pay" | "Enable order pay page optimizations" | On |

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above. With PRO, this setting also affects the order received page and the order pay page.

Before going live: on a staging site, check the checkboxes and the shipping and payment method selectors at checkout, on desktop and mobile. With PRO, check the cart and order pay page too. The PRO side cart is off by default. If you turn it on, check its buttons, including when hovering over them. If the site uses a child theme, check the same pages with that child theme.

## Known issues

- Dark mode: the dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout colors on a staging site before going live.
- Terms checkbox: with the Twenty Twenty-One theme, the terms and conditions checkbox on the checkout page appears as a narrow dark bar. Check the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Twenty Twenty-One theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-One since Lite 4.0.4. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-One since PRO 5.1.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### What changes for checkboxes with this theme?

At checkout, Lite overrides the theme's checkbox styles, restores the browser's checkbox appearance and removes the extra check mark the theme draws.

### Does the side cart use the theme's button styles?

The PRO side cart is off by default. Its checkout button and cross sell add to cart buttons use the theme's button colors and fonts.

### Are there right-to-left styles for this theme?

The PRO side cart is off by default and has a right-to-left stylesheet for this theme. Lite has no separate right-to-left stylesheet for this theme, and loads the normal stylesheet in that case.

### Can I keep the theme's own checkbox appearance at checkout?

At checkout, Lite overrides the theme's checkbox styles, restores the browser's checkbox appearance and removes the extra check mark the theme draws. There is no admin setting that turns this compatibility on or off.
