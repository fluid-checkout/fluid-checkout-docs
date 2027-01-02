---
title: "Blocksy Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Blocksy and Blocksy Companion (Premium). See quantity fields, sticky elements, color modes and the side cart."
sidebar_label: "Blocksy"
slug: /themes/blocksy
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Blocksy and Blocksy Companion (Premium)?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Blocksy and for Blocksy Companion (Premium). Lite adjusts the quantity fields, the sticky elements and the field styles for Blocksy. With Blocksy Companion (Premium), it also supports the Blocksy light and dark color modes."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Blocksy's off-canvas cart drawer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the PRO side cart on, the Blocksy header cart opens the side cart, and the Blocksy dropdown and off-canvas cart drawers are disabled. The header cart icon stays. See Side cart for more on the header cart. Without the PRO side cart, how the Blocksy cart drawer behaves is not confirmed. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Can I use Blocksy's header and footer on the Fluid Checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Go to WP Admin > Fluid Checkout > Settings and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\". How the Blocksy header and footer look on the checkout page is not confirmed. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Do Blocksy's WooCommerce checkout styling options conflict with Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This is not confirmed for options beyond the ones on this page. Check them on a staging site before going live. On the checkout page, the plugin turns off the Blocksy custom quantity fields, because the Blocksy increase and decrease buttons would double the plugin quantity spinner."
      }
    },
    {
      "@type": "Question",
      "name": "How do I match Fluid Checkout button colors to Blocksy?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The field accent color uses the Blocksy palette color. PRO has the Design editor, where you can change checkout colors and button styles. Developers can change colors with CSS."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Blocksy Theme for WooCommerce

Fluid Checkout has compatibility code for the Blocksy theme by CreativeThemes and for Blocksy Companion (Premium). Lite adjusts the quantity fields, the sticky elements and the field styles for Blocksy, and supports the Blocksy light and dark color modes with Blocksy Companion (Premium). With the PRO side cart on, the Blocksy header cart opens the side cart. This page covers what the compatibility code does, the difference between Lite and PRO, and the settings that matter. Blocksy Companion (Premium) also has its own guide: [Blocksy Companion Pro compatibility](https://docs.fluidcheckout.com/compatibility/plugins/blocksy-companion-pro/).

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Blocksy and Blocksy Companion (Premium)

Quantity fields (Lite): on the checkout page, Lite turns off the Blocksy custom quantity fields, because the Blocksy increase and decrease buttons would double the plugin quantity spinner.

Sticky elements (Lite): when the theme header is shown, Lite reads the Blocksy sticky header settings and positions the sticky progress bar and order summary relative to the sticky Blocksy header, separately for desktop and mobile.

Field styling and colors (Lite):

- Lite sets the Blocksy field height and border radius.
- Lite uses the Blocksy palette color  `--theme-palette-color-1`  as the field accent color.
- Styles adjust payment method logos and the Select2 clear button.

Child themes: a child theme of Blocksy still gets the Blocksy compatibility code, as long as the parent theme folder keeps the slug `blocksy`.

![Desktop checkout with the Blocksy theme, showing the checkout steps and the order summary.](./img/blocksy-checkout-desktop.webp)

![Mobile checkout with the Blocksy theme.](./img/blocksy-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Quantity fields | Turns off the Blocksy custom quantity fields on checkout | Same, and also turns them off on the cart page and while the side cart renders |
| Sticky elements with the theme header | Positions the sticky progress bar and order summary relative to the sticky Blocksy header | Same, plus the cart sidebar |
| Field styling and colors | Sets the Blocksy field variables and uses the Blocksy palette color as the field accent color | Same |
| Light and dark color modes | With Blocksy Companion (Premium): reads the Blocksy header color mode and applies the dark mode variables in dark mode | Same, and reuses the same attributes on the cart page |
| Cart page | Not applicable | Handles the container class and the content section class, and styles the cart content area |
| Header cart and side cart | Lite has no side cart | With the PRO side cart on: the Blocksy header cart opens the side cart, and the Blocksy cart drawers are disabled |
| Order received page | Not applicable | Styles for the order received header and overview |
| Blocksy specific setting | None | None |

## Light and dark color modes

With Blocksy Companion (Premium), Lite reads the color mode of the Blocksy header color mode switcher. The default color mode can be light, dark or system. Lite adds a color mode attribute. Going by the styles, when Blocksy's color mode is dark, Fluid Checkout uses its built-in dark colors. The Design editor dark colors are not used for Blocksy dark mode, unless the Design editor also turns on dark mode, for example with its Color scheme set to always dark. PRO reuses the same attributes on the cart page.

![Checkout with the Blocksy theme in dark mode, with Blocksy Companion (Premium) active.](./img/blocksy-checkout-dark-mode.webp)

## Header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Blocksy header cart icon shows on the checkout page with "Theme's header and footer".

With the PRO side cart on:

- The Blocksy header cart opens the side cart.
- The Blocksy dropdown and off-canvas cart drawers are disabled, and the header cart icon stays.
- The Blocksy Customizer "Cart Drawer Type" control is hidden.
- The header cart link address is set to the cart page, so the side cart can open from it; clicking it opens the side cart.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Side cart opened from the Blocksy header cart icon, with PRO active and the side cart on.](./img/blocksy-pro-side-cart-header-cart.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Blocksy header and footer on the checkout page. How the Blocksy header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

## Colors and buttons

The field accent color uses the Blocksy palette color `--theme-palette-color-1`. To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

## Recommended settings

There is no setting specific to Blocksy.

To keep the Blocksy header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Blocksy checkout styling options: the compatibility code handles only the items listed on this page. Whether other Blocksy checkout styling options conflict with the plugin is not confirmed. Check it on a staging site before going live.
- Repeated cart refresh: PRO 5.1.1 fixed the repeated cart refresh with Blocksy.

## Frequently asked questions

### Is Fluid Checkout compatible with Blocksy and Blocksy Companion (Premium)?

Fluid Checkout has compatibility code for Blocksy and for Blocksy Companion (Premium). Lite adjusts the quantity fields, the sticky elements and the field styles for Blocksy. With Blocksy Companion (Premium), it also supports the Blocksy light and dark color modes.

### Does Fluid Checkout work with Blocksy's off-canvas cart drawer?

With the PRO side cart on, the Blocksy header cart opens the side cart, and the Blocksy dropdown and off-canvas cart drawers are disabled. The header cart icon stays. See [Side cart](https://fluidcheckout.com/docs/feature-side-cart/) for more on the header cart. Without the PRO side cart, how the Blocksy cart drawer behaves is not confirmed. Check it on a staging site before going live.

### Can I use Blocksy's header and footer on the Fluid Checkout page?

Yes. Go to WP Admin > Fluid Checkout > Settings and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". How the Blocksy header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

### Do Blocksy's WooCommerce checkout styling options conflict with Fluid Checkout?

This is not confirmed for options beyond the ones on this page. Check them on a staging site before going live. On the checkout page, the plugin turns off the Blocksy custom quantity fields, because the Blocksy increase and decrease buttons would double the plugin quantity spinner.

### How do I match Fluid Checkout button colors to Blocksy?

The field accent color uses the Blocksy palette color. PRO has the Design editor, where you can change checkout colors and button styles. Developers can change colors with CSS.
