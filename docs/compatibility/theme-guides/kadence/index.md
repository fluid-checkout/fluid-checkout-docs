---
title: "Kadence Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Kadence and Kadence Shop Kit. See the checkout container, the PRO cart page, cross sells and the Shop Kit notices."
sidebar_label: "Kadence"
slug: /themes/kadence
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Kadence theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Kadence theme and for Kadence Shop Kit. Lite adjusts the checkout container and the field styles for Kadence. PRO adjusts the optimized cart page and the cross sells."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Kadence Shop Kit and its Checkout Editor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Kadence Shop Kit. It covers the Shop Kit snackbar notices on the checkout and the cart, and the Shop Kit custom cart notices. There is no dedicated compatibility code for the Shop Kit Checkout Editor. Check its field changes and custom fields in the checkout on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How does the optimized cart page work with the Kadence cart summary?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the optimized cart page on, the Kadence cart form wrappers and the Kadence cart summary title are removed. When the optimized cross sells layout is used, the Kadence icons are removed from the cross sell add to cart buttons."
      }
    },
    {
      "@type": "Question",
      "name": "How do I match Fluid Checkout colors to my Kadence palette?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The field accent color uses the Kadence button background color from the Kadence global palette. Check the other Kadence colors on the checkout on a staging site before going live. To change checkout colors, see Design editor and Customize colors."
      }
    },
    {
      "@type": "Question",
      "name": "Does Kadence need Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the checkout container and field style changes for Kadence, and the Shop Kit snackbar notices on the checkout. PRO adds the cart page and cross sell changes, and the Shop Kit cart notice handling."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Kadence Theme for WooCommerce

Fluid Checkout has compatibility code for the Kadence theme and for Kadence Shop Kit. Lite adjusts the checkout container and the field styles for Kadence. PRO adjusts the optimized cart page and the cross sells. The Shop Kit compatibility code handles Shop Kit snackbar notices and custom cart notices. This page covers what the compatibility code does and the difference between Lite and PRO.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Kadence and Kadence Shop Kit

The Kadence compatibility code loads when Kadence is the active theme or the parent of the active child theme, as long as the parent theme folder keeps the slug `kadence`.

Kadence (including Kadence Shop Kit) is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

Checkout container and content section (Lite):

- Content section: when "Theme's header and footer" is selected, Lite adds the Kadence class  `site-container`  to the checkout content section. With the default "Distraction free header and footer", it does not.

Field styles (Lite): Lite sets the field height and border radius for Kadence, and uses the Kadence button background color from the Kadence global palette as the field accent color.

![Desktop checkout with the Kadence theme, showing the checkout steps and the order summary.](./img/kadence-checkout-desktop.webp)

![Mobile checkout with the Kadence theme.](./img/kadence-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout container and field styles | Adds `site-container` with the theme header and footer, sets the field styles | Same, from Lite code |
| Cart page | Not part of Lite | Removes the Kadence cart form wrappers and the Kadence cart summary title, and adds `site-container` to the cart content section with the theme header and footer |
| Cross sells | Not part of Lite | Removes the Kadence icons from the add to cart buttons of the optimized cross sells layout, on the cart page and in the side cart (PRO, off by default) |
| Kadence Shop Kit | Handles Shop Kit snackbar notices on the checkout | Moves Shop Kit custom cart notices on the cart page, and handles Shop Kit snackbar notices on the cart |
| Child themes | A child theme of Kadence gets the Kadence compatibility code | Same |
| Setting specific to Kadence | None | None |

## Cart page summary title and cross sells (PRO)

When the optimized cart page is on, PRO removes the Kadence cart form wrappers and the Kadence cart summary title. When the optimized cart page shows the theme header and footer, PRO adds the Kadence class `site-container` to the cart content section.

On the cart page and in the side cart (PRO, off by default), when the optimized cross sells layout is used, PRO removes the Kadence icons that Kadence adds to the add to cart buttons.

For the cart page settings, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the Kadence theme, showing the cross sells, with PRO active.](./img/kadence-pro-cart-page-cross-sells-1.webp)

## Kadence Shop Kit notices

The Kadence Shop Kit compatibility code handles Shop Kit notices:

- Checkout (Lite): when the Shop Kit snackbar notices are on for the checkout, coupon code messages show in the general notices section, and success messages are not hidden.
- Cart page (PRO): PRO moves the Shop Kit custom cart notices into the cart sections of the optimized cart page.
- Cart page (PRO): when the Shop Kit snackbar notices are on for the cart, PRO applies the same coupon message settings and turns off scrolling to notices.

The Shop Kit compatibility code covers only these notices. There is no dedicated compatibility code for the Shop Kit Checkout Editor. Check the Checkout Editor field changes and custom fields in the checkout on a staging site before going live.

For checkout fields, see [Customize checkout fields](https://fluidcheckout.com/docs/customize-checkout-fields/).

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Kadence header and footer on the checkout page. Check how the Kadence header and footer look on the checkout page on a staging site before going live.

## Colors and buttons

The field accent color uses the Kadence button background color from the Kadence global palette. Check the other Kadence colors, the Kadence typography and the Kadence buttons on the checkout on a staging site before going live.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

## Recommended settings

There is no setting specific to Kadence or Kadence Shop Kit. The compatibility code runs automatically.

To keep the Kadence header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Kadence Shop Kit Checkout Editor: there is no dedicated compatibility code for it. Check its field changes and custom fields in the checkout on a staging site before going live.
- Kadence header cart and the PRO side cart (off by default): if you use the side cart, check the Kadence header cart icon on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/)

## Frequently asked questions

### Is Fluid Checkout compatible with the Kadence theme?

Fluid Checkout has compatibility code for the Kadence theme and for Kadence Shop Kit. Lite adjusts the checkout container and the field styles for Kadence. PRO adjusts the optimized cart page and the cross sells.

### Does Fluid Checkout work with Kadence Shop Kit and its Checkout Editor?

Fluid Checkout has compatibility code for Kadence Shop Kit. It covers the Shop Kit snackbar notices on the checkout and the cart, and the Shop Kit custom cart notices. There is no dedicated compatibility code for the Shop Kit Checkout Editor. Check its field changes and custom fields in the checkout on a staging site before going live.

### How does the optimized cart page work with the Kadence cart summary?

With PRO and the optimized cart page on, the Kadence cart form wrappers and the Kadence cart summary title are removed. When the optimized cross sells layout is used, the Kadence icons are removed from the cross sell add to cart buttons.

### How do I match Fluid Checkout colors to my Kadence palette?

The field accent color uses the Kadence button background color from the Kadence global palette. Check the other Kadence colors on the checkout on a staging site before going live. To change checkout colors, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

### Does Kadence need Fluid Checkout PRO or does Lite work too?

Lite includes the checkout container and field style changes for Kadence, and the Shop Kit snackbar notices on the checkout. PRO adds the cart page and cross sell changes, and the Shop Kit cart notice handling.
