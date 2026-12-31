---
title: "GeneratePress Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for GeneratePress and GP Premium. See the field colors, the GP Premium sticky menu handling and the PRO cart page."
sidebar_label: "GeneratePress"
slug: /themes/generatepress
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the GeneratePress theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the GeneratePress theme. Lite sets the checkout field styles, uses the GeneratePress form field border and background colors, and uses the GeneratePress accent color as the field accent color."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with GP Premium?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for GP Premium, in both Lite and PRO. When the GP Premium sticky menu is on and the checkout shows the theme header and footer, the sticky progress bar and the sticky order summary stay below the sticky menu."
      }
    },
    {
      "@type": "Question",
      "name": "How do I control the checkout width with GeneratePress?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The GeneratePress compatibility code in Lite does not change the checkout container or the layout width. Check how the GeneratePress content width applies to the checkout on a staging site before going live. See Checkout layout options."
      }
    },
    {
      "@type": "Question",
      "name": "How do I match Fluid Checkout button colors to GeneratePress?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The GeneratePress compatibility code has no mapping for GeneratePress button colors. Check the GeneratePress button styles on the checkout on a staging site before going live. To change button styles, see Customize button styles."
      }
    },
    {
      "@type": "Question",
      "name": "Does GeneratePress need Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the field styles for GeneratePress and the GP Premium sticky menu handling on the checkout. PRO adds a container on the optimized cart page and the sticky menu handling for the cart sidebar."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with GeneratePress Theme for WooCommerce

Fluid Checkout has compatibility code for the GeneratePress theme and for GP Premium. Lite sets the checkout field styles, partly from the GeneratePress form color settings. With the GP Premium sticky menu and the theme header, the sticky progress bar and order summary stay below the header. PRO adds a container on the optimized cart page. This page covers what the compatibility code does and the difference between Lite and PRO.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with GeneratePress and GP Premium

The GeneratePress compatibility code loads when GeneratePress is the active theme or the parent of the active child theme, as long as the parent theme folder keeps the slug `generatepress`.

GeneratePress (including GP Premium) is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

Field styles (Lite):

- Lite sets the field height and left padding for GeneratePress.
- Lite uses the GeneratePress form field border and background colors for its fields. If they are not set, it uses its own defaults.
- Lite uses the GeneratePress accent color as the field accent color.
- Select2 single selection fields use the same field border and background colors.

Cart page (PRO): PRO adds a container on the optimized cart page.

![Desktop checkout with the GeneratePress theme, showing the checkout steps and the order summary.](./img/generatepress-checkout-desktop.webp)

![Mobile checkout with the GeneratePress theme.](./img/generatepress-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Field styles | Sets the field height and padding, uses the GeneratePress form colors and accent color | Same, from Lite code |
| GP Premium sticky menu | Keeps the sticky progress bar and order summary below the sticky menu | Same, plus the sticky cart sidebar on the optimized cart page |
| Cart page container | Not part of Lite | Adds a container on the optimized cart page |
| Child themes | A child theme of GeneratePress gets the GeneratePress compatibility code | Same |
| Setting specific to GeneratePress | None | None |

## GeneratePress layout width and the checkout container

The GeneratePress compatibility code in Lite does not change the checkout container or the layout width. Check how the GeneratePress content width applies to the checkout on a staging site before going live.

For the checkout layout, see [Checkout layout options](https://fluidcheckout.com/docs/feature-checkout-layout-options/).

## GP Premium sticky menu

The GP Premium compatibility code only adjusts sticky elements for the GP Premium sticky menu. It is in both Lite and PRO.

On the checkout, it applies when all of these are true:

- The checkout shows the theme header and footer.
- GP Premium is active.
- The GP Premium sticky menu is on.

Then the sticky progress bar and the sticky order summary stay below the sticky menu. PRO does the same for the sticky cart sidebar on the optimized cart page, when the cart shows the theme header and footer. This is automatic. There is no setting to change.

![Checkout scrolled with the GP Premium sticky menu fixed at the top, and the sticky order summary below the menu.](./img/generatepress-gp-premium-sticky-menu-checkout-1.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the GeneratePress header and footer on the checkout page. Check how the GeneratePress header and footer look on the checkout page on a staging site before going live.

## Colors and buttons

The checkout fields use the GeneratePress form border color, form background color and accent color. The GeneratePress compatibility code has no mapping for GeneratePress button colors. Check the GeneratePress typography and button styles on the checkout on a staging site before going live.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/), [Customize colors](https://fluidcheckout.com/docs/customize-colors/) and [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

## Recommended settings

There is no setting specific to GeneratePress or GP Premium. The compatibility code runs automatically.

To keep the GeneratePress header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Checkout width: the GeneratePress compatibility code in Lite does not change the checkout container or the layout width. Check how the GeneratePress content width applies to the checkout on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/)

## Frequently asked questions

### Is Fluid Checkout compatible with the GeneratePress theme?

Fluid Checkout has compatibility code for the GeneratePress theme. Lite sets the checkout field styles, uses the GeneratePress form field border and background colors, and uses the GeneratePress accent color as the field accent color.

### Does Fluid Checkout work with GP Premium?

Fluid Checkout has compatibility code for GP Premium, in both Lite and PRO. When the GP Premium sticky menu is on and the checkout shows the theme header and footer, the sticky progress bar and the sticky order summary stay below the sticky menu.

### How do I control the checkout width with GeneratePress?

The GeneratePress compatibility code in Lite does not change the checkout container or the layout width. Check how the GeneratePress content width applies to the checkout on a staging site before going live. See [Checkout layout options](https://fluidcheckout.com/docs/feature-checkout-layout-options/).

### How do I match Fluid Checkout button colors to GeneratePress?

The GeneratePress compatibility code has no mapping for GeneratePress button colors. Check the GeneratePress button styles on the checkout on a staging site before going live. To change button styles, see [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

### Does GeneratePress need Fluid Checkout PRO or does Lite work too?

Lite includes the field styles for GeneratePress and the GP Premium sticky menu handling on the checkout. PRO adds a container on the optimized cart page and the sticky menu handling for the cart sidebar.
