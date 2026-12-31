---
title: "Hestia Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Hestia theme. See how Lite adapts the checkout layout, fields and fixed header, and what PRO adds for the cart."
sidebar_label: "Hestia"
slug: /themes/hestia
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Hestia?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite adapts the checkout to Hestia's layout, fields and fixed header. PRO adds matching changes for the cart page, the Split design template, Address Book and order details."
      }
    },
    {
      "@type": "Question",
      "name": "Is Hestia compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout Lite has had compatibility code for Hestia since Lite 1.5.0. Fluid Checkout PRO includes the Lite features and has had its own compatibility code for Hestia since PRO 2.1.7."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the Hestia header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Checkout\", and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO change on the cart page with Hestia?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the cart page feature is enabled and the cart uses the theme's header and footer, PRO adds the Hestia header and containers. It also adjusts cart spacing, the cross-sell layout, buttons and product name styles."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Hestia compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Hestia is active."
      }
    },
    {
      "@type": "Question",
      "name": "Do the Hestia header and container appear with the default checkout template?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The default \"Checkout template\" is \"Distraction free header and footer\". The Hestia header, container and sticky header changes apply only when the page uses the theme's header and footer."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Hestia Theme for WooCommerce

Fluid Checkout has compatibility code for the Hestia theme by ThemeIsle, available since Lite 1.5.0. Fluid Checkout adapts the checkout to Hestia's layout, fields and fixed header. Fluid Checkout PRO adds matching changes for the cart page, the Split design template, Address Book and order details.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Hestia

The compatibility code loads automatically when Hestia is active.

Lite adapts the checkout to Hestia:

- Checkout layout: Lite stops adding its own container class. When the checkout uses the theme's header and footer, Lite adds Hestia's page header, if the theme provides it, and wraps the checkout in Hestia's page containers. It also adds Hestia's raised container style according to Hestia's boxed layout setting.
- Sticky elements: when the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to Hestia's fixed top navigation bar.
- Form fields: Lite sets the checkout field height and left padding, and uses purple as the accent color. On the account edit address page, the field height is set separately. Lite also adjusts checkbox spacing, text field padding, wrapper spacing and the Select2 arrow.

For other compatible themes, see the [theme compatibility list](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with Hestia using the theme header and footer.](./img/hestia-checkout-theme-header.webp)

## Cart page, Address Book and order details in PRO

PRO adds compatibility changes for Hestia on other pages:

- Cart page: when the cart page feature is enabled and the cart uses the theme's header and footer, PRO adds the same Hestia header and containers. With the cart page feature enabled, PRO also removes Hestia's wrappers around the cart totals. PRO also adjusts cart spacing, the cross-sell layout, buttons and product name styles, and positions the cart sidebar relative to Hestia's fixed top navigation bar when the cart uses the theme's header and footer.
- Form fields: PRO reuses the Lite form field styles on the cart page.
- Split design template: PRO adapts the Split design template to Hestia's container on the checkout, cart and order pay pages.
- Address Book: PRO sets the classes of the Address Book save button and adds spacing below the Address Book actions.
- Order details: PRO makes the customer address columns full width on the order details.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![PRO cart page with Hestia.](./img/hestia-pro-cart.webp)

![Mobile checkout with Hestia.](./img/hestia-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky elements and form fields | Yes | Included from Lite |
| Cart page layout and styles | No dedicated changes | Yes |
| Split design template | No dedicated styles | Yes, since 3.0.0 |
| Address Book and order details | No dedicated changes | Yes |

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

No setting turns this compatibility code on or off. It loads automatically when Hestia is active.

The PRO cart page changes require "Enable cart page optimizations". In WP Admin > Fluid Checkout > Settings, under "Cart" > "Cart optimizations", this setting is on by default.

## Known issues

- Theme header and footer: the Hestia header, container and sticky header changes apply only when the checkout or cart uses the theme's header and footer.
- Side cart: there is no dedicated Hestia compatibility for the PRO side cart. The PRO side cart is off by default.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Hestia?

Lite adapts the checkout to Hestia's layout, fields and fixed header. PRO adds matching changes for the cart page, the Split design template, Address Book and order details.

### Is Hestia compatibility included in Fluid Checkout Lite or PRO?

Fluid Checkout Lite has had compatibility code for Hestia since Lite 1.5.0. Fluid Checkout PRO includes the Lite features and has had its own compatibility code for Hestia since PRO 2.1.7.

### How do I keep the Hestia header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### What does PRO change on the cart page with Hestia?

When the cart page feature is enabled and the cart uses the theme's header and footer, PRO adds the Hestia header and containers. It also adjusts cart spacing, the cross-sell layout, buttons and product name styles.

### Do I need to turn on the Hestia compatibility code?

No. It loads automatically when Hestia is active.

### Do the Hestia header and container appear with the default checkout template?

No. The default "Checkout template" is "Distraction free header and footer". The Hestia header, container and sticky header changes apply only when the page uses the theme's header and footer.
