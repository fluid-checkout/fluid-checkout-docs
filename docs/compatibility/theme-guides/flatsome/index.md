---
title: "Flatsome Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Flatsome theme. See how it handles Flatsome floating labels, the checkout header and the PRO side cart."
sidebar_label: "Flatsome"
slug: /themes/flatsome
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Flatsome WooCommerce theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Flatsome theme, including its floating labels. Lite also adjusts the checkout header, the terms and privacy text, and the checkout layout for Flatsome. PRO connects the Flatsome header cart to the side cart when the side cart is on."
      }
    },
    {
      "@type": "Question",
      "name": "Should I disable Flatsome's focused checkout or floating labels?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You do not need to turn off floating labels. When the Flatsome floating labels option is on, the plugin rebuilds the floating labels after checkout updates. The focus recovery is fine on desktop and does not work well on mobile devices. Whether to change the Flatsome focused checkout is not confirmed. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Flatsome's slide-out cart drawer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the PRO side cart on, the Flatsome header cart opens the side cart, and the Flatsome dropdown and off-canvas mini cart are disabled. The header cart icon and count stay. See Side cart for more on the header cart. Without the PRO side cart, how the Flatsome cart drawer behaves is not confirmed. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Can I keep my Flatsome header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Go to WP Admin > Fluid Checkout > Settings and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\". How the Flatsome header and footer look on the checkout page is not confirmed. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Do Flatsome color and button settings apply to Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This is not confirmed. Check them on a staging site before going live. PRO has the Design editor, where you can change checkout colors and button styles. Developers can change button styles with CSS."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Flatsome Theme for WooCommerce

Fluid Checkout has compatibility code for the Flatsome theme by UX-Themes, including its floating labels. Lite also adjusts the checkout header, the terms and privacy text, and the checkout layout for Flatsome. With the PRO side cart on, the Flatsome header cart opens the side cart. This page covers what the compatibility code does, the difference between Lite and PRO, and the known limits.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with the Flatsome theme

Floating labels (Lite): when the Flatsome floating labels option is on, Lite loads a script that rebuilds the Flatsome floating labels after checkout updates, and removes the enhanced select assets on the checkout page. Styles position the Flatsome floating labels.

Checkout header (Lite):

- Lite turns off the Flatsome sticky header on the checkout page.
- With "Distraction free header and footer", Lite shows the Flatsome logo in the checkout header, unless a logo image is set in the Fluid Checkout settings.
- Styles adjust the checkout header and the flyout order summary when the admin bar is shown.

Terms and privacy (Lite):

- Lite moves the Flatsome privacy policy text back to the terms area.
- Terms open in a new tab instead of the Flatsome terms lightbox on the checkout page, and the lightbox is removed.

Layout (Lite): Lite does not add the theme container class. Styles adjust the content area width, the step edit, save and next step buttons, and Select2 fields. Styles also stop leftover popup backgrounds from capturing clicks on the checkout page.

Child themes: a child theme of Flatsome still gets the Flatsome compatibility code, as long as the parent theme folder keeps the slug `flatsome`.

![Desktop checkout with the Flatsome theme and Flatsome floating labels on, showing the checkout steps and the order summary.](./img/flatsome-checkout-desktop-floating-labels.webp)

![Mobile checkout with the Flatsome theme.](./img/flatsome-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Floating labels | Rebuilds the Flatsome floating labels after checkout updates when the option is on | Same, from Lite code |
| Checkout header | Turns off the Flatsome sticky header on checkout, and shows the theme logo in the checkout header with "Distraction free header and footer" | Same |
| Terms and privacy | Moves the privacy policy text back to the terms area and opens terms in a new tab | Same |
| Layout | Adjusts the content area width, step buttons and Select2 fields | Same, plus styles for the cart page content width and international phone inputs |
| Cart page | Not applicable | Removes the Flatsome continue shopping link and a Flatsome cart totals hook on the cart |
| Header cart and side cart | Lite has no side cart | With the PRO side cart on: the Flatsome header cart opens the side cart, and the Flatsome mini cart is disabled |
| Flatsome specific setting | None | None |

## Header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Flatsome header cart icon shows on the checkout page with "Theme's header and footer".

With the PRO side cart on:

- The Flatsome header cart opens the side cart.
- The Flatsome dropdown and off-canvas mini cart are disabled, and the header cart icon and count stay.
- The Flatsome ajax add to cart script is removed.
- Leftover mini cart panels are hidden.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Side cart opened from the Flatsome header cart icon, with PRO active and the side cart on.](./img/flatsome-pro-side-cart-header-cart.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Flatsome header and footer on the checkout page. How the Flatsome header and footer, and UX Blocks, look on the checkout page is not confirmed. Check it on a staging site before going live.

## Colors and buttons

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/). Whether Flatsome color and button settings apply to the checkout is not confirmed. Check it on a staging site before going live.

## Recommended settings

There is no setting specific to Flatsome.

To keep the Flatsome header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Floating labels on mobile: the focus recovery for the Flatsome floating labels is fine on desktop and does not work well on mobile devices.
- Place order section: since Lite 4.1.4, Fluid Checkout does not send its place order section back on some checkout updates. This stops payment iframes reloading when theme shortcodes such as  `[row]`  are used in the terms page content.
- Flatsome focused checkout and breadcrumb progress bar: not handled in the compatibility code. Their behaviour with the plugin is not confirmed. Check it on a staging site before going live.

## Frequently asked questions

### Is Fluid Checkout compatible with the Flatsome WooCommerce theme?

Fluid Checkout has compatibility code for the Flatsome theme, including its floating labels. Lite also adjusts the checkout header, the terms and privacy text, and the checkout layout for Flatsome. PRO connects the Flatsome header cart to the side cart when the side cart is on.

### Should I disable Flatsome's focused checkout or floating labels?

You do not need to turn off floating labels. When the Flatsome floating labels option is on, the plugin rebuilds the floating labels after checkout updates. The focus recovery is fine on desktop and does not work well on mobile devices. Whether to change the Flatsome focused checkout is not confirmed. Check it on a staging site before going live.

### Does Fluid Checkout work with Flatsome's slide-out cart drawer?

With the PRO side cart on, the Flatsome header cart opens the side cart, and the Flatsome dropdown and off-canvas mini cart are disabled. The header cart icon and count stay. See [Side cart](https://fluidcheckout.com/docs/feature-side-cart/) for more on the header cart. Without the PRO side cart, how the Flatsome cart drawer behaves is not confirmed. Check it on a staging site before going live.

### Can I keep my Flatsome header and footer on the checkout page?

Yes. Go to WP Admin > Fluid Checkout > Settings and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". How the Flatsome header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

### Do Flatsome color and button settings apply to Fluid Checkout?

This is not confirmed. Check them on a staging site before going live. PRO has the Design editor, where you can change checkout colors and button styles. Developers can change button styles with CSS.
