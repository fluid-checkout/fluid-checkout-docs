---
title: "Neve Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Neve theme. See the Neve checkout markup, field styles, the PRO cart page and the header cart with the side cart."
sidebar_label: "Neve"
slug: /themes/neve
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Neve theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Neve theme. Lite removes the Neve checkout wrappers and sets the field styles for Neve. With PRO and the side cart on, the Neve header cart icon opens the side cart."
      }
    },
    {
      "@type": "Question",
      "name": "Does the Fluid Checkout side cart work with the Neve header cart icon?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the side cart on, the Neve header cart icon opens the side cart, and the Neve mini cart panel is hidden. See Side cart for more on the header cart."
      }
    },
    {
      "@type": "Question",
      "name": "Which Neve mini cart style should I use with the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "You do not need to change it. With PRO and the side cart on, the Neve mini cart style is set to link automatically, and the Neve mini cart panel is hidden."
      }
    },
    {
      "@type": "Question",
      "name": "Does Neve need Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the Neve checkout markup and field style changes. The side cart is a PRO feature. With PRO and the side cart on, the Neve header cart icon opens the side cart."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Neve Theme for WooCommerce

Fluid Checkout has compatibility code for the Neve theme. Lite removes the Neve checkout wrappers and sets the field styles for Neve. With PRO and the side cart on, the Neve header cart icon opens the side cart, and the Neve mini cart panel is hidden. This page covers what the compatibility code does, the difference between Lite and PRO, and the Neve header cart.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with the Neve theme

The Neve compatibility code loads when Neve is the active theme or the parent of the active child theme, as long as the parent theme folder keeps the slug `neve`.

Neve is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

Neve checkout markup (Lite): Lite removes the wrappers that Neve adds around the checkout form, and removes the Neve move of the coupon form.

Field styles (Lite): Lite sets the field height, left padding, border radius and border width for Neve, and uses the Neve secondary accent color as the field accent color.

Styles (Lite): styles adjust coupon code messages, because Neve styles notices as banners. Styles also adjust payment methods and Select2 fields.

Cart page (PRO): when the optimized cart page shows the theme header and footer, PRO adds the Neve class `container` to the cart content section.

![Desktop checkout with the Neve theme, showing the checkout steps and the order summary.](./img/neve-checkout-desktop.webp)

![Mobile checkout with the Neve theme.](./img/neve-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Neve checkout markup and field styles | Removes the Neve checkout wrappers and the Neve coupon form move, sets the field styles | Same, from Lite code |
| Cart page container | Not part of Lite | Adds `container` to the cart content section when the theme header and footer are shown |
| Header cart and side cart | Lite has no side cart | With the PRO side cart on: the Neve header cart icon opens the side cart, the Neve mini cart style is set to link, and the Neve mini cart panel is hidden |
| Child themes | A child theme of Neve gets the Neve compatibility code | Same |
| Setting specific to Neve | None | None |

## Neve header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Neve header cart handling only applies when the side cart is on.

With the PRO side cart on:

- The Neve header cart icon opens the side cart.
- PRO sets the Neve mini cart style to link, which removes the dropdown and the Neve Pro off canvas markup.
- PRO hides the Neve mini cart panel on every page, including the cart and checkout pages, where the side cart is not displayed.

You do not need to change the Neve mini cart style yourself.

When the side cart is off, none of this handling applies.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![PRO side cart open over the Neve shop page, with the side cart on.](./img/neve-pro-side-cart-header-cart-1.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Neve header and footer on the checkout page. Check how the Neve header and footer look on the checkout page on a staging site before going live.

## Colors and buttons

The field accent color uses the Neve secondary accent color. Check the other Neve colors, the Neve typography and the Neve buttons on the checkout on a staging site before going live.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

## Recommended settings

There is no setting specific to Neve. The Neve compatibility code runs automatically.

To keep the Neve header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Neve Pro: there is no separate compatibility code for the Neve Pro plugin. Check Neve Pro on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/)

## Frequently asked questions

### Is Fluid Checkout compatible with the Neve theme?

Fluid Checkout has compatibility code for the Neve theme. Lite removes the Neve checkout wrappers and sets the field styles for Neve. With PRO and the side cart on, the Neve header cart icon opens the side cart.

### Does the Fluid Checkout side cart work with the Neve header cart icon?

With PRO and the side cart on, the Neve header cart icon opens the side cart, and the Neve mini cart panel is hidden. See [Side cart](https://fluidcheckout.com/docs/feature-side-cart/) for more on the header cart.

### Which Neve mini cart style should I use with the side cart?

You do not need to change it. With PRO and the side cart on, the Neve mini cart style is set to link automatically, and the Neve mini cart panel is hidden.

### Does Neve need Fluid Checkout PRO or does Lite work too?

Lite includes the Neve checkout markup and field style changes. The side cart is a PRO feature. With PRO and the side cart on, the Neve header cart icon opens the side cart.
