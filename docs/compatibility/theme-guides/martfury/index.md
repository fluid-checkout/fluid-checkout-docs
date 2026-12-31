---
title: "Martfury Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Martfury theme. See how Lite adapts the checkout layout, form fields and dropdowns, and what PRO adds for carts."
sidebar_label: "Martfury"
slug: /themes/martfury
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
        "name": "What does the compatibility code do for Martfury?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adapts the checkout layout, form fields, payment methods and dropdowns. PRO adapts the PRO cart container, sidebar and content width."
        }
      },
      {
        "@type": "Question",
        "name": "Is Martfury compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.3.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 1.6.0."
        }
      },
      {
        "@type": "Question",
        "name": "How do I use the Martfury header and footer at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Go to WP Admin > Fluid Checkout > Settings and set \"Checkout\" > \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "Does the Martfury cart use the same header and footer setting as checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. In WP Admin > Fluid Checkout > Settings, the PRO cart uses \"Cart\" > \"Header and footer template\", which defaults to \"Theme's header and footer\". Checkout uses \"Checkout\" > \"Checkout template\", which defaults to \"Distraction free header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Martfury compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Martfury is the parent theme or the child theme."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for Martfury?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite has a right-to-left stylesheet for Martfury, and PRO has a right-to-left stylesheet for its cart."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Martfury Theme for WooCommerce

Fluid Checkout has compatibility code for the Martfury theme by DrFuri, available since Lite 2.3.0. Fluid Checkout adapts the checkout layout, form fields and dropdowns to the theme. Fluid Checkout PRO adds its own compatibility code since PRO 1.6.0.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Martfury

The compatibility code loads automatically when Martfury is the parent theme or the child theme.

- Checkout container: Lite does not add its own container class. When the checkout uses the theme's header and footer, Lite places the checkout content in the theme's container.
- Sticky elements: when the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's main header.
- Content width: Lite adds small side padding to the checkout content on narrower screens and sets the content width and padding on wider screens.
- Form fields: Lite sets the height and left padding of form fields and uses the theme's main background color as their accent color.
- Payment methods and dropdowns: Lite makes the payment methods background transparent and adjusts the padding and arrow position of Select2 dropdowns.
- PRO cart container: when the cart uses the theme's header and footer, PRO places the PRO cart content in the theme's container and positions the cart sidebar relative to the theme's main header.
- PRO cart width: PRO applies the same content widths and padding to the PRO cart.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with Martfury's own header and footer.](./img/martfury-checkout-theme-header.webp)

![PRO cart page with Martfury.](./img/martfury-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Martfury | Yes, since 2.3.0 | Included from Lite; additional PRO code since 1.6.0 |
| Checkout layout, sticky elements, form fields and dropdowns | Yes | Included from Lite |
| PRO cart container, sidebar and content width | No dedicated compatibility code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Martfury is the parent theme or the child theme.

In WP Admin > Fluid Checkout > Settings:

- "Checkout" > "Checkout template": "Distraction free header and footer" (default) or "Theme's header and footer".
- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.
- PRO "Cart" > "Header and footer template": "Distraction free header and footer" or "Theme's header and footer" (default). This setting is separate from the checkout "Checkout template".

## Known issues

- Default checkout template: with the default distraction free header and footer, Lite does not place the checkout in the Martfury container or position the sticky elements relative to the Martfury header.
- Sticky elements: when the checkout uses the theme's header and footer, Lite positions the sticky elements relative to the Martfury header without checking a Martfury setting. Check the sticky progress bar and sidebar on desktop and mobile on a staging site before going live.
- Theme folder: the compatibility code loads only when the parent theme or child theme folder keeps its original name, `martfury`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Martfury?

Lite adapts the checkout layout, form fields, payment methods and dropdowns. PRO adapts the PRO cart container, sidebar and content width.

### Is Martfury compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.3.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 1.6.0.

### How do I use the Martfury header and footer at checkout?

Go to WP Admin > Fluid Checkout > Settings and set "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Does the Martfury cart use the same header and footer setting as checkout?

No. In WP Admin > Fluid Checkout > Settings, the PRO cart uses "Cart" > "Header and footer template", which defaults to "Theme's header and footer". Checkout uses "Checkout" > "Checkout template", which defaults to "Distraction free header and footer".

### Do I need to turn on the Martfury compatibility code?

No. It loads automatically when Martfury is the parent theme or the child theme.

### Are there right-to-left styles for Martfury?

Yes. Lite has a right-to-left stylesheet for Martfury, and PRO has a right-to-left stylesheet for its cart.
