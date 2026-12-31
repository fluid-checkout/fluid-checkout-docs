---
title: "Beaver Builder Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Beaver Builder Theme. See how Lite adapts the checkout layout and button colors, and what PRO adds to other pages."
sidebar_label: "Beaver Builder Theme"
slug: /themes/beaver-builder-theme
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
        "name": "What does the compatibility code do for Beaver Builder Theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adapts the checkout layout, sticky elements, button colors and form fields to the theme. PRO adds changes for the cart, order details and order pay pages."
        }
      },
      {
        "@type": "Question",
        "name": "Is Beaver Builder Theme compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.1.9. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.8."
        }
      },
      {
        "@type": "Question",
        "name": "How do I use the Beaver Builder Theme header and footer at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Go to WP Admin > Fluid Checkout > Settings and set \"Checkout\" > \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "Which colors does Lite use for checkout buttons with Beaver Builder Theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite uses the theme's accent colors for primary and secondary buttons. When \"Button Style\" in the theme Customizer is set to \"Custom\", Lite uses the custom button colors."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Beaver Builder Theme compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Beaver Builder Theme is the parent theme or the child theme."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Beaver Builder Theme for WooCommerce

Fluid Checkout has compatibility code for Beaver Builder Theme, available since Lite 3.1.9. Fluid Checkout adapts the checkout layout to the theme and uses the theme's colors for checkout buttons. Fluid Checkout PRO adds its own compatibility code since PRO 2.1.8.

We recommend that you check the checkout, cart and order received pages on a staging site before going live. Check both checkout header and footer options and your "Button Style" setting, and check the positions of the sticky progress bar and sidebar.

## Compatibility with Beaver Builder Theme

The compatibility code loads automatically when Beaver Builder Theme is the parent theme or the child theme.

- Checkout layout: Lite does not add its own container class. When the checkout uses the theme's header and footer, Lite wraps the checkout in the theme's containers.
- Sticky elements: Lite positions the sticky progress bar and sidebar relative to the theme header when the checkout uses the theme's header and footer and "Fixed Header" is set to "Fixed", "Fade In" or "Shrink".
- Button colors: Lite uses the theme's accent colors for primary and secondary buttons. When "Button Style" is "Custom", Lite uses the custom button colors.
- Form fields and dropdowns: Lite adjusts the size, spacing, borders and font size of form fields, and sets the border color of Select2 dropdowns.
- PRO cart layout: when the cart uses the theme's header and footer, PRO wraps the PRO cart in the theme's containers and positions the cart sidebar relative to the theme header under the same "Fixed Header" conditions as checkout.
- PRO cart dropdowns and cross-sells: PRO applies the same Select2 dropdown styles to the PRO cart and positions the loading indicator on cross-sell add-to-cart buttons.
- PRO order details: PRO uses the wide order details layout.
- PRO order pay page: PRO adjusts the split design template on the order pay page.

This page covers Beaver Builder Theme, not the Beaver Builder page builder plugin.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the Beaver Builder Theme header and footer and a fixed header.](./img/beaver-builder-theme-checkout-fixed-header.webp)

![Checkout buttons with custom Beaver Builder Theme button colors.](./img/beaver-builder-theme-custom-buttons.webp)

![PRO cart page with Beaver Builder Theme.](./img/beaver-builder-theme-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Beaver Builder Theme | Yes, since 3.1.9 | Included from Lite; additional PRO code since 2.1.8 |
| Checkout layout, button colors, form fields and dropdowns | Yes | Included from Lite |
| PRO cart layout, dropdowns and cross-sells | No dedicated compatibility code | Yes |
| PRO order details and order pay page | No dedicated compatibility code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Beaver Builder Theme is the parent theme or the child theme.

In WP Admin > Fluid Checkout > Settings:

- "Checkout" > "Checkout template": "Distraction free header and footer" (default) or "Theme's header and footer".
- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.
- PRO "Cart" > "Header and footer template": "Distraction free header and footer" or "Theme's header and footer" (default). This setting is separate from the checkout "Checkout template".

In the Beaver Builder Theme Customizer:

- "Fixed Header": "Fade In" by default. The other options are "Disabled", "Fixed" and "Shrink".
- "Theme Medium Breakpoint": 992 by default. Lite uses this breakpoint to position the sticky elements.
- "Button Style": options "None (default)" and "Custom".

## Known issues

- Theme page header: in version 5.1.1, the theme page header shows on the PRO order received page. Check the PRO order received page on a staging site before going live.
- Sticky elements: Lite does not adjust the sticky progress bar and sidebar when the theme's fixed header is disabled or when the distraction free header and footer is used.
- Theme colors: Lite does not apply the theme's colors if the required theme functions are missing.
- Theme folder: the compatibility code loads only when the parent theme or child theme folder keeps its original name, `bb-theme`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Beaver Builder Theme?

Lite adapts the checkout layout, sticky elements, button colors and form fields to the theme. PRO adds changes for the cart, order details and order pay pages.

### Is Beaver Builder Theme compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.1.9. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.8.

### How do I use the Beaver Builder Theme header and footer at checkout?

Go to WP Admin > Fluid Checkout > Settings and set "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Which colors does Lite use for checkout buttons with Beaver Builder Theme?

Lite uses the theme's accent colors for primary and secondary buttons. When "Button Style" in the theme Customizer is set to "Custom", Lite uses the custom button colors.

### Do I need to turn on the Beaver Builder Theme compatibility code?

No. It loads automatically when Beaver Builder Theme is the parent theme or the child theme.
