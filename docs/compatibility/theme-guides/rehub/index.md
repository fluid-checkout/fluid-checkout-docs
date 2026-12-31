---
title: "Rehub Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Rehub Theme. See how Lite adapts checkout buttons, form fields and sticky elements, and what PRO adds for the cart."
sidebar_label: "Rehub"
slug: /themes/rehub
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
        "name": "Is compatibility with Rehub Theme included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Rehub Theme since Lite 4.0.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Rehub Theme since PRO 3.0.2."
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
        "name": "Where do the checkout button colors come from with this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "From the theme. Lite uses the theme's offer button colors and hover colors. You can find these options under \"Color schema of website\" in the theme options."
        }
      },
      {
        "@type": "Question",
        "name": "When do sticky checkout elements follow the theme header?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Only when the checkout uses the theme's header and footer and \"Sticky Menu Bar\" is on. \"Sticky Menu Bar\" is under \"Main Header Options\" in the theme options and is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, in Lite, which has a right-to-left stylesheet for this theme. PRO has no separate right-to-left stylesheet for this theme and loads the normal stylesheet."
        }
      },
      {
        "@type": "Question",
        "name": "How does using the theme's header and footer affect other PRO pages?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, choosing the theme's header and footer stops PRO from using its distraction free order received template. On block themes, it also disables the PRO layout for the order pay page."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Rehub Theme for WooCommerce

Fluid Checkout has compatibility code for Rehub Theme by Wpsoul, available since Lite 4.0.2. It uses the theme's offer button colors and adapts form fields and sticky checkout elements. Fluid Checkout PRO adds styles for the cart and order details with Rehub Theme.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout: Lite makes these changes:

- Removes the theme's content around the order review
- Stops the plugin from adding its own container class
- Removes the theme's content before the place order section while the order is processing

Buttons and form fields: Lite makes these changes:

- Applies the theme's offer button colors and hover colors to buttons
- Sets the height, padding, font size and borders of form fields
- Uses different form field styles on the theme's page template for system pages

Checkout styles (Lite): Lite removes shadows from the buttons used to move through checkout and from notices, and adjusts content padding, validation fields and Select2 borders.

Sticky elements (Lite): when the checkout uses the theme's header and footer and "Sticky Menu Bar" is on, Lite positions the sticky progress bar and sidebar relative to the theme's sticky header.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme's header and footer and the sticky menu bar on.](./img/rehub-theme-checkout-theme-header.webp)

![Checkout with custom offer button colors from the theme.](./img/rehub-theme-checkout-button-colors.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, buttons, form fields and sticky elements | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated compatibility code | Positions the sticky cart sidebar relative to the theme's sticky header under the same conditions |
| Cart buttons and table | No dedicated compatibility code | Removes shadows from cross sell buttons and keeps the cart table as a table on screens up to 767 pixels wide |
| Order details | No dedicated compatibility code | Adjusts the layout of direct bank transfer details |

## Cart page and order details in PRO

When the PRO cart uses the theme's header and footer and "Sticky Menu Bar" is on, PRO positions the sticky cart sidebar relative to the theme's sticky header. The PRO cart has its own setting for choosing the header and footer, WP Admin > Fluid Checkout > Settings > "Cart" > "Header and footer template", with the options "Distraction free header and footer" and "Theme's header and footer".

PRO removes shadows from cross sell buttons and keeps the cart table as a table on screens up to 767 pixels wide. In order details, PRO adjusts the layout of direct bank transfer details.

![PRO cart page with the theme active.](./img/rehub-theme-pro-cart-page.webp)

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
| "Thank you" | "Enable thank you page and order details optimizations" | On |

The theme option "Main Header Options" > "Sticky Menu Bar" is off by default.

Under "Color schema of website", the theme has these options:

- "Offer buttons color"
- "Offer button hover color"
- "Offer button text color"
- "Offer button Hover text color"

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above. With PRO, this setting also affects the order received page and the order pay page.

Before going live: on a staging site, check the button colors and form fields at checkout with both "Checkout template" options. With PRO, check the cart on desktop and mobile, and check the details of an order paid by direct bank transfer. If the site uses a child theme, repeat the same checks with that child theme active.

## Known issues

- Sticky elements: the sticky progress bar and sidebar do not follow the theme's sticky header when the distraction free header and footer is used, or when "Sticky Menu Bar" is off. "Sticky Menu Bar" is off by default. Check the sticky elements on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Rehub Theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Rehub Theme since Lite 4.0.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Rehub Theme since PRO 3.0.2.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Where do the checkout button colors come from with this theme?

From the theme. Lite uses the theme's offer button colors and hover colors. You can find these options under "Color schema of website" in the theme options.

### When do sticky checkout elements follow the theme header?

Only when the checkout uses the theme's header and footer and "Sticky Menu Bar" is on. "Sticky Menu Bar" is under "Main Header Options" in the theme options and is off by default.

### Are there right-to-left styles for this theme?

Yes, in Lite, which has a right-to-left stylesheet for this theme. PRO has no separate right-to-left stylesheet for this theme and loads the normal stylesheet.

### How does using the theme's header and footer affect other PRO pages?

With PRO, choosing the theme's header and footer stops PRO from using its distraction free order received template. On block themes, it also disables the PRO layout for the order pay page.
