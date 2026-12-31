---
title: "The7 Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for The7. See how Lite adapts form fields and header sections, and what PRO adds for the cart and account pages."
sidebar_label: "The7"
slug: /themes/the7
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the The7 theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for The7 since Lite 4.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for The7 since PRO 3.0.3."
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
      "name": "How do I show the theme's additional header sections?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Integrations\", and turn on \"Additional header sections\" under \"Theme The7\". It is off by default. In the distraction free checkout and cart, the theme's slideshow stays hidden."
      }
    },
    {
      "@type": "Question",
      "name": "Can a theme template override the page templates Fluid Checkout provides for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's header cart icon open the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The PRO side cart is off by default. When you turn on \"Enable the side cart drawer\", the theme's header cart icons open the PRO side cart, and PRO hides the theme's own header mini cart."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets for the cart and edit address. The PRO side cart is off by default and also has a right-to-left stylesheet."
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

# Compatibility with The7 Theme for WooCommerce

Fluid Checkout has compatibility code for the The7 theme by Dream-Theme, available since Lite 4.0.3. Fluid Checkout matches its form fields to The7's design settings. The7's extra header sections are hidden on the checkout by default, and you can choose to show them. Fluid Checkout PRO adds changes for the cart page, account and order pages, and connects The7's header cart icons to the PRO side cart. The PRO side cart is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Distraction free checkout (Lite): Lite uses a page template made for this theme when the checkout uses the distraction free header and footer.

Additional header sections (Lite):

- By default, Lite removes the theme's fancy header, slideshow, page title and cart progress sections from the checkout.
- When "Additional header sections" is on, the distraction free checkout shows the theme's fancy header, page title and cart progress, but not the theme's slideshow.
- When the checkout uses the theme's header and footer and "Additional header sections" is on, all of these theme sections stay in place.

Sticky elements (Lite): when the checkout uses the theme's header and footer and the theme's floating navigation is enabled, Lite positions the sticky progress bar and order summary relative to that navigation. This applies to the Slide, Fade and Sticky floating navigation styles. Lite also styles the distraction free checkout header for certain floating navigation styles.

Form fields (Lite): Lite takes the field height, padding, border, corner radius, font size and background from the theme.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). Related guides: [Impreza](https://docs.fluidcheckout.com/compatibility/themes/impreza/) and [Uncode](https://docs.fluidcheckout.com/compatibility/themes/uncode/).

![Default distraction free checkout with the theme active.](./img/the7-checkout-distraction-free.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout template, header sections, sticky elements and form fields | Yes | Same, PRO includes all Lite features |
| PRO pages and header sections | No dedicated changes | By default, removes the same theme sections from the PRO cart, thank you and order pay pages when those features are on |
| Cart page | No dedicated cart changes | Uses a distraction free cart template made for this theme, styles cart items, and gives the shipping calculator button the theme's accent color |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. When it is on, the theme's header cart icons open it, and the theme's own header mini cart is hidden |
| Account and order pages | No dedicated order styles | Adds styles for account details, Address Book edit address, order details and order pay |

## Cart page, side cart and other pages in PRO

PRO uses a distraction free cart template made for this theme. PRO styles cart items and gives the shipping calculator button the theme's accent color. When the cart uses the theme's header and footer, the cart sidebar follows the theme's floating navigation in the same way as the checkout.

By default, PRO removes the theme's fancy header, slideshow, page title and cart progress sections from the PRO cart, thank you and order pay pages when those features are on. When "Additional header sections" is on, the distraction free PRO cart shows the theme's fancy header, page title and cart progress, but not the slideshow.

The PRO side cart is off by default. When it is on, the theme's header cart icons open the PRO side cart, and PRO disables and hides the theme's own header mini cart. For more details, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

PRO adds styles for account details, including the EU VAT field, Address Book edit address, order details and order pay.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![The PRO side cart, which is off by default, opened from the theme's header cart icon.](./img/the7-pro-side-cart.webp)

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

The compatibility code loads automatically. One optional setting is specific to this theme:

| Settings section | Setting | Default |
|---|---|---|
| "Integrations" > "Theme The7" | "Additional header sections" | Off |

Find it in WP Admin > Fluid Checkout > Settings > "Integrations" > "Theme The7". The checkbox is labelled: Output additional header sections if enabled in the theme settings.

These settings in WP Admin > Fluid Checkout > Settings control the PRO features for these pages:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Cart" > "Side cart" | "Enable the side cart drawer" | Off |
| "Thank you" | "Enable thank you page and order details optimizations" | On |
| "Order pay" | "Enable order pay page optimizations" | On |

Before going live: On a staging site, check the checkout, cart, thank you and order pay pages with "Additional header sections" on and off, using both "Checkout template" options. Check the floating navigation style your site uses. The PRO side cart is off by default. If you turn it on, check each header cart icon.

## Known issues

- Slideshow: in the distraction free checkout and cart, turning on "Additional header sections" shows the theme's fancy header, page title and cart progress, but not the theme's slideshow. Check the checkout and cart on a staging site before going live.
- Floating navigation: the sticky progress bar and order summary follow the theme's navigation only with the Slide, Fade and Sticky floating navigation styles. Check the sticky elements on a staging site before going live.
- Page sidebar: The7 adds a right sidebar to pages by default. With the theme header enabled, disable the page sidebar on the checkout page to use the full width.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the The7 theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for The7 since Lite 4.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for The7 since PRO 3.0.3.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### How do I show the theme's additional header sections?

Go to WP Admin > Fluid Checkout > Settings, open "Integrations", and turn on "Additional header sections" under "Theme The7". It is off by default. In the distraction free checkout and cart, the theme's slideshow stays hidden.

### Can a theme template override the page templates Fluid Checkout provides for this theme?

Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default.

### Does the theme's header cart icon open the side cart?

The PRO side cart is off by default. When you turn on "Enable the side cart drawer", the theme's header cart icons open the PRO side cart, and PRO hides the theme's own header mini cart.

### Are there right-to-left styles for this theme?

Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets for the cart and edit address. The PRO side cart is off by default and also has a right-to-left stylesheet.

### Does the checkout follow this theme's dark mode?

The dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout on a staging site before going live.
