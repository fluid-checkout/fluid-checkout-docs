---
title: "Qi Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Qi theme. See how Lite adjusts the checkout form fields and order summary, and what PRO adds for the cart."
sidebar_label: "Qi"
slug: /themes/qi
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
        "name": "Is compatibility with Qi included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has compatibility code for Qi. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Qi since PRO 1.5.3."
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
        "name": "Does this compatibility code change the button colors?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code for this theme does not set button colors. The separate Lite compatibility code for the Qode Framework plugin applies that plugin's button colors."
        }
      },
      {
        "@type": "Question",
        "name": "When does the PRO cart use the theme's content grid?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Only when \"Enable cart page optimizations\" is on and the cart uses the theme's header and footer. With the default settings, both conditions are met. The cart header and footer are set in WP Admin > Fluid Checkout > Settings > \"Cart\" > \"Header and footer template\"."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Only for the PRO order pay page, which has a separate right-to-left stylesheet for this theme. Lite has no separate right-to-left stylesheet for this theme and loads the normal stylesheet."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Qi Theme for WooCommerce

Fluid Checkout has compatibility code for Qi by Qode Interactive. It adjusts the checkout layout, form fields and order summary. Fluid Checkout PRO adds styles for the cart and order pay pages with Qi.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite): Lite makes these changes:

- Wraps the checkout form in the theme's wrapper, starting before the checkout cart notices and ending after the checkout form
- Removes padding from the checkout content container
- Removes the set width of checkout notices

Form fields (Lite): Lite makes these changes:

- Sets the height and left padding of form fields
- Adjusts the spacing of validation checks for dropdown fields
- Sets the bottom margin of form rows
- Adjusts the padding of Select2 dropdowns

Order summary (Lite): Lite makes these changes:

- Adjusts the width of the order summary
- Adjusts the table borders, cell padding and table heading font size
- Sets the line height of the mobile close button for the order summary

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout showing the order summary with the theme active.](./img/qi-checkout-order-summary.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, form fields and order summary | Yes | Same, PRO includes all Lite features |
| Cart container | No dedicated compatibility code | Adds the theme's content grid class to the cart content, when "Enable cart page optimizations" is on and the cart uses the theme's header and footer |
| Cart styles | No dedicated compatibility code | Adjusts the cart content widths, coupon button, cart form and proceed to checkout area |
| Order pay page | No dedicated compatibility code | Reuses the checkout order summary styles |

## Cart and order pay pages in PRO

PRO adds the theme's content grid class to the cart content when both of these apply:

- "Enable cart page optimizations" is on. It is on by default.
- The cart uses the theme's header and footer. The default for "Header and footer template" is "Theme's header and footer".

On the cart, PRO makes these style changes:

- Sets responsive widths for the cart content grid
- Positions the button that applies a coupon
- Makes the cart form full width on screens from 1025 pixels wide
- Adjusts the area with the button to proceed to checkout

![PRO cart page with the theme's header and footer.](./img/qi-pro-cart-page.webp)

On the order pay page, PRO reuses the checkout order summary styles.

## Recommended settings

No setting is specific to this theme. The compatibility code loads automatically.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Cart optimizations" | "Enable cart page optimizations" | On |
| "Cart" | "Header and footer template" | "Theme's header and footer" |

Before going live: on a staging site, check the form fields, notices and order summary at checkout on desktop and mobile. With PRO, check the cart with both "Header and footer template" options, and check an order pay page. If the site uses a child theme, repeat the same checks with that child theme active.

## Known issues

- Button colors: the compatibility code for this theme does not set button colors. The separate Lite compatibility code for the Qode Framework plugin applies that plugin's button colors. Check the button colors on a staging site before going live.
- PRO cart container: PRO changes the cart container only when "Enable cart page optimizations" is on and the cart uses the theme's header and footer. Check the cart layout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Qi included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has compatibility code for Qi. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Qi since PRO 1.5.3.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does this compatibility code change the button colors?

No. The compatibility code for this theme does not set button colors. The separate Lite compatibility code for the Qode Framework plugin applies that plugin's button colors.

### When does the PRO cart use the theme's content grid?

Only when "Enable cart page optimizations" is on and the cart uses the theme's header and footer. With the default settings, both conditions are met. The cart header and footer are set in WP Admin > Fluid Checkout > Settings > "Cart" > "Header and footer template".

### Are there right-to-left styles for this theme?

Only for the PRO order pay page, which has a separate right-to-left stylesheet for this theme. Lite has no separate right-to-left stylesheet for this theme and loads the normal stylesheet.
