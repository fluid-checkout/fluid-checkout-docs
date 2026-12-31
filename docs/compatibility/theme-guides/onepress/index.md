---
title: "OnePress Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the OnePress theme. See how Lite adjusts checkout fields and uses the theme's accent color, and what PRO adds."
sidebar_label: "OnePress"
slug: /themes/onepress
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for OnePress?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite adjusts checkout fields to OnePress and uses the theme's accent color. When the checkout uses the theme's header and footer, Lite also adapts the checkout layout and sticky elements. PRO adds matching changes for the cart page and the Split design template."
      }
    },
    {
      "@type": "Question",
      "name": "Is OnePress compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout Lite has had compatibility code for OnePress since Lite 1.2.1. Fluid Checkout PRO includes the Lite features and has had its own compatibility code for OnePress since PRO 2.1.6."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the OnePress header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Checkout\", and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO change on the cart page with OnePress?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the PRO cart page uses the theme's header and footer, PRO wraps the cart in OnePress's content container and positions the cart sidebar relative to the OnePress fixed header, unless the OnePress sticky header is disabled."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the OnePress compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when OnePress is active."
      }
    },
    {
      "@type": "Question",
      "name": "When do the OnePress container and sticky header changes apply?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "They apply only when the checkout, or the PRO cart page, uses the theme's header and footer. The sticky progress bar, sidebar and cart sidebar are positioned relative to the OnePress fixed header unless the OnePress sticky header is disabled."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with OnePress Theme for WooCommerce

Fluid Checkout has compatibility code for the OnePress theme by FameThemes, available since Lite 1.2.1. Fluid Checkout adjusts checkout fields to OnePress and uses the theme's accent color. Fluid Checkout PRO adds matching changes for the cart page and the Split design template.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with OnePress

The compatibility code loads automatically when OnePress is active.

Lite adapts the checkout to OnePress:

- Checkout fields: Lite sets the checkout field height and left padding, and the spacing of the password validation check mark. It uses OnePress's accent color as the field accent.
- Checkout layout: when the checkout uses the theme's header and footer, Lite wraps the checkout in OnePress's content container.
- Sticky elements: when the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the OnePress fixed header, unless the OnePress sticky header is disabled.

For other compatible themes, see the [theme compatibility list](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with OnePress using the theme header and footer.](./img/onepress-checkout-theme-header.webp)

## Cart page and Split design template in PRO

PRO adds compatibility changes for OnePress:

- Cart page: when the PRO cart page uses the theme's header and footer, PRO wraps the cart in the same OnePress content container, and positions the cart sidebar relative to the OnePress fixed header, unless the OnePress sticky header is disabled.
- Split design template: PRO adapts the Split design template to OnePress's container on the checkout, cart and order pay pages.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![PRO cart page with OnePress.](./img/onepress-pro-cart.webp)

![Mobile checkout with OnePress.](./img/onepress-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout fields and accent color | Yes | Included from Lite |
| Checkout layout and sticky elements with the theme's header and footer | Yes | Included from Lite |
| Cart page container and sticky sidebar | No dedicated changes | Yes, since 2.1.6 |
| Split design template | No dedicated styles | Yes, since 3.0.0 |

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

No setting turns this compatibility code on or off. It loads automatically when OnePress is active.

## Known issues

- Theme header and footer: the OnePress container and sticky header changes apply only when the checkout or cart uses the theme's header and footer.
- Other pages: there is no dedicated OnePress compatibility for the PRO side cart, the thank you page or Address Book. The PRO side cart is off by default.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for OnePress?

Lite adjusts checkout fields to OnePress and uses the theme's accent color. When the checkout uses the theme's header and footer, Lite also adapts the checkout layout and sticky elements. PRO adds matching changes for the cart page and the Split design template.

### Is OnePress compatibility included in Fluid Checkout Lite or PRO?

Fluid Checkout Lite has had compatibility code for OnePress since Lite 1.2.1. Fluid Checkout PRO includes the Lite features and has had its own compatibility code for OnePress since PRO 2.1.6.

### How do I keep the OnePress header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### What does PRO change on the cart page with OnePress?

When the PRO cart page uses the theme's header and footer, PRO wraps the cart in OnePress's content container and positions the cart sidebar relative to the OnePress fixed header, unless the OnePress sticky header is disabled.

### Do I need to turn on the OnePress compatibility code?

No. It loads automatically when OnePress is active.

### When do the OnePress container and sticky header changes apply?

They apply only when the checkout, or the PRO cart page, uses the theme's header and footer. The sticky progress bar, sidebar and cart sidebar are positioned relative to the OnePress fixed header unless the OnePress sticky header is disabled.
