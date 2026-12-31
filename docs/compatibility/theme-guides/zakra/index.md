---
title: "Zakra Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Zakra. See how Lite adapts checkout fields and quantity buttons, and what PRO adds for fields on the cart page."
sidebar_label: "Zakra"
slug: /themes/zakra
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Zakra theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Zakra since Lite 1.2.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Zakra since PRO 2.1.6."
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
        "text": "The accent background of fields uses the theme's primary color. The compatibility code for this theme does not set button colors from the theme."
      }
    },
    {
      "@type": "Question",
      "name": "What happens to the theme's quantity buttons?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite removes the theme's own minus and plus buttons before and after WooCommerce quantity fields. This removal is not limited to the checkout page."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite has a right-to-left stylesheet for this theme."
      }
    },
    {
      "@type": "Question",
      "name": "Does the checkout follow this theme's dark mode?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout on a staging site before going live."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Zakra Theme for WooCommerce

Fluid Checkout has compatibility code for the Zakra theme by ThemeGrill, available since Lite 1.2.1. Fluid Checkout uses Zakra's primary color as the accent color of checkout fields, adjusts the form fields and removes Zakra's own quantity buttons. Fluid Checkout PRO adjusts the form fields on its cart page for Zakra.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Form fields (Lite):

- Lite sets the checkout field height, left padding, corner radius and border color.
- The accent background of fields uses the theme's primary color.

Quantity buttons (Lite): Lite removes the theme's own minus and plus buttons before and after WooCommerce quantity fields.

Form row spacing (Lite): Lite removes the right margin of WooCommerce form rows other than the first one in a row.

The compatibility code for this theme does not set button colors from the theme.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the distraction free header and footer, showing the address fields.](./img/zakra-checkout-distraction-free.webp)

![Checkout with the theme active and the theme's header and footer.](./img/zakra-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Form fields, quantity buttons and form row spacing | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | When "Enable cart page optimizations" is on, sets separate field height, left padding and corners on the cart page |

## Cart page in PRO

When "Enable cart page optimizations" is on, PRO sets the field height, left padding and corners on the cart page separately from the checkout fields.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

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

The PRO cart page uses the setting "Enable cart page optimizations" in WP Admin > Fluid Checkout > Settings > "Cart". It is on by default.

Before going live: On a staging site, check the quantity fields on product pages, the cart and the checkout. If you change the theme's primary color, check the field accent color too. If you use a child theme, repeat these checks with that child theme.

## Known issues

- Quantity buttons: the removal of the theme's quantity buttons is not limited to the checkout page. Check the quantity fields on other pages of a staging site before going live.
- PRO cart buttons: the PRO cart's "Proceed to checkout" and cross-sell "Select options" buttons appear as plain text links. Turning on Fluid Checkout's custom button design or colors may help. Check the cart page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Zakra theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Zakra since Lite 1.2.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Zakra since PRO 2.1.6.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Where does the checkout field accent color come from with this theme?

The accent background of fields uses the theme's primary color. The compatibility code for this theme does not set button colors from the theme.

### What happens to the theme's quantity buttons?

Lite removes the theme's own minus and plus buttons before and after WooCommerce quantity fields. This removal is not limited to the checkout page.

### Are there right-to-left styles for this theme?

Yes. Lite has a right-to-left stylesheet for this theme.

### Does the checkout follow this theme's dark mode?

The dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout on a staging site before going live.
