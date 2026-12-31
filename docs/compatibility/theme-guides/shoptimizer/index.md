---
title: "Shoptimizer Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Shoptimizer WooCommerce theme. See how it handles the theme progress bar, checkout fields and PRO side cart."
sidebar_label: "Shoptimizer"
slug: /themes/shoptimizer
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Shoptimizer WooCommerce theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Shoptimizer theme. Lite adjusts the checkout layout, the sticky progress bar and order summary, and the field styles for Shoptimizer. PRO also connects the Shoptimizer header cart to the side cart when the side cart is on."
      }
    },
    {
      "@type": "Question",
      "name": "Should I disable Shoptimizer's built-in distraction-free checkout when using Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This is not confirmed. The compatibility code does not handle a Shoptimizer distraction-free checkout option, so there is no confirmed recommendation to turn it off. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Shoptimizer's slide-out mini cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the PRO side cart on, the Shoptimizer header cart opens the side cart, and the Shoptimizer cart drawer is removed so only the side cart shows. Without the PRO side cart, Lite does not change the Shoptimizer mini cart. See Side cart for more on the header cart."
      }
    },
    {
      "@type": "Question",
      "name": "How do I match Fluid Checkout colors to my Shoptimizer theme palette?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO has the Design editor, where you can change checkout colors and button styles. Developers can change colors with CSS. See Design editor and Customize colors."
      }
    },
    {
      "@type": "Question",
      "name": "Does Shoptimizer require Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite has the Shoptimizer compatibility code for the checkout layout, the sticky elements and the field styles. PRO adds the cart page and side cart handling for Shoptimizer. Lite includes the Shoptimizer compatibility code for the checkout, so you do not need PRO for it."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Shoptimizer Theme for WooCommerce

Fluid Checkout has compatibility code for the Shoptimizer theme by CommerceGurus. Lite adjusts the checkout layout, the sticky progress bar and order summary, and the field styles for Shoptimizer. With the PRO side cart on, the Shoptimizer header cart opens the side cart. This page covers what the compatibility code does, the difference between Lite and PRO, and the settings that matter.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with the Shoptimizer theme

Checkout layout (Lite):

- Progress bar: Lite removes the cart and checkout progress bar that Shoptimizer adds.
- Product thumbnails: Lite removes the duplicate product thumbnail that Shoptimizer adds to the item names in the order summary.
- Quantity fields: Lite removes the checkout quantity customization from Shoptimizer.
- Coupon form: Lite removes the Shoptimizer coupon form shown after the checkout form.
- Container: Lite does not add the theme container class on the checkout page.

Sticky progress bar and order summary (Lite): when the theme header is shown on the checkout page, Lite positions the sticky progress bar and order summary relative to the Shoptimizer header. It uses:

- `.site-header`  on small screens
- `.col-full-nav`  on desktop
- `.header-4-container`  when the Shoptimizer header layout is  `header-4`

Field styling (Lite): Lite sets the Shoptimizer field height, border radius and border color. Its styles adjust:

- Select2 fields
- The order summary
- The place order button, where the theme padlock icon is restored
- The stacking order of the mobile menu and overlays
- The admin preview frame

Child themes: a child theme of Shoptimizer still gets the Shoptimizer compatibility code, as long as the parent theme folder keeps the slug `shoptimizer`.

![Desktop checkout with the Shoptimizer theme, showing the checkout steps and the order summary.](./img/shoptimizer-checkout-desktop.webp)

![Mobile checkout with the Shoptimizer theme, with the mobile menu closed.](./img/shoptimizer-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout | Removes the Shoptimizer progress bar, the duplicate product thumbnail, the checkout quantity customization, and the coupon form after the checkout form | Same, from Lite code |
| Sticky progress bar and order summary with the theme header | Positioned relative to the Shoptimizer header | Same |
| Field styling | Sets the Shoptimizer field variables and adjusts Select2 fields, the order summary, the place order button and the mobile menu stacking order | Same |
| Cart page | Not applicable | With the PRO cart page on: removes theme cross-sell hooks that would duplicate, removes the Shoptimizer quantity spinner script on the cart, uses the same sticky header logic for the cart sidebar, and adjusts the apply button classes of the Points and Rewards plugin |
| Header cart and side cart | Lite has no side cart. The Shoptimizer mini cart is unchanged by Lite | With the PRO side cart on: the Shoptimizer header cart opens the side cart, and the Shoptimizer cart drawer is removed |
| Shoptimizer specific setting | None | None |

## Header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Shoptimizer header cart icon shows on the checkout page with "Theme's header and footer".

With the PRO side cart on:

- The Shoptimizer header cart opens the side cart.
- The Shoptimizer cart drawer is removed, so only the side cart shows.
- The Shoptimizer quantity buttons are removed inside the side cart, and during its refreshes, to avoid doubled quantity buttons.
- A compatibility script handles add to cart on product archives.

Without the PRO side cart, Lite does not change the Shoptimizer mini cart.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Side cart opened from the Shoptimizer header cart icon, with PRO active and the side cart on.](./img/shoptimizer-pro-side-cart-header-cart.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

The sticky positioning relative to the Shoptimizer header applies only when the theme header is shown. How the Shoptimizer header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

## Colors and buttons

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/). Developers can use the CSS guides [Customize colors](https://fluidcheckout.com/docs/customize-colors/) and [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/), which both use Shoptimizer as their CSS example.

## Recommended settings

There is no setting specific to Shoptimizer. The compatibility code runs automatically when Shoptimizer is the active theme or its parent theme.

To keep the Shoptimizer header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Shoptimizer distraction-free checkout: how Shoptimizer's own distraction-free checkout option interacts with the plugin is unknown. There is no confirmed recommendation to turn it off. Check it on a staging site before going live.

## Frequently asked questions

### Is Fluid Checkout compatible with the Shoptimizer WooCommerce theme?

Fluid Checkout has compatibility code for the Shoptimizer theme. Lite adjusts the checkout layout, the sticky progress bar and order summary, and the field styles for Shoptimizer. PRO also connects the Shoptimizer header cart to the side cart when the side cart is on.

### Should I disable Shoptimizer's built-in distraction-free checkout when using Fluid Checkout?

This is not confirmed. The compatibility code does not handle a Shoptimizer distraction-free checkout option, so there is no confirmed recommendation to turn it off. Check it on a staging site before going live.

### Does Fluid Checkout work with Shoptimizer's slide-out mini cart?

With the PRO side cart on, the Shoptimizer header cart opens the side cart, and the Shoptimizer cart drawer is removed so only the side cart shows. Without the PRO side cart, Lite does not change the Shoptimizer mini cart. See [Side cart](https://fluidcheckout.com/docs/feature-side-cart/) for more on the header cart.

### How do I match Fluid Checkout colors to my Shoptimizer theme palette?

PRO has the Design editor, where you can change checkout colors and button styles. Developers can change colors with CSS. See Design editor and Customize colors.

### Does Shoptimizer require Fluid Checkout PRO or does Lite work too?

Lite has the Shoptimizer compatibility code for the checkout layout, the sticky elements and the field styles. PRO adds the cart page and side cart handling for Shoptimizer. Lite includes the Shoptimizer compatibility code for the checkout, so you do not need PRO for it.
