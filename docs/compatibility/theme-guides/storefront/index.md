---
title: "Storefront Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Storefront WooCommerce theme. See the header and footer options, the PRO side cart, child themes and Powerpack."
sidebar_label: "Storefront"
slug: /themes/storefront
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the official WooCommerce Storefront theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Storefront theme. Lite adjusts the checkout container and the coupon apply button. With the PRO side cart on, the Storefront header cart opens the side cart."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Storefront child themes?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A child theme of Storefront still gets the Storefront compatibility code, as long as the parent theme folder keeps the slug storefront. How Storefront child themes behave on the checkout page is not confirmed. Check a child theme on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Can I keep the Storefront header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Go to WP Admin > Fluid Checkout > Settings and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work alongside Storefront Powerpack?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the plugin, the checkout options of Storefront Powerpack are disabled and cannot be enabled again. See Compatibility with plugin Storefront Powerpack for details."
      }
    },
    {
      "@type": "Question",
      "name": "Can I customize Storefront checkout colors without writing CSS?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, with PRO. The Design editor lets you change checkout colors and button styles without writing CSS. Developers can also change button styles with CSS."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Storefront Theme for WooCommerce

Fluid Checkout has compatibility code for the Storefront theme by WooCommerce. The Storefront compatibility code is small: it adjusts the checkout container and the coupon apply button. With the PRO side cart on, the Storefront header cart opens the side cart. This page covers what the compatibility code does, the checkout header and footer, child themes, and Storefront Powerpack.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with the Storefront theme

Checkout (Lite):

- Container: Lite does not add the theme container class on the checkout page.
- Coupon button: Lite adds the Storefront button classes  `button alt`  to the coupon code apply button.

Order received page (PRO): PRO styles reset the margin and padding of the page header on the order received page.

![Desktop checkout with the Storefront theme, showing the distraction free header and the order summary.](./img/storefront-checkout-desktop.webp)

![Mobile checkout with the Storefront theme.](./img/storefront-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout container and coupon apply button | Yes | Same, from Lite code |
| Storefront Powerpack checkout options | Disabled | Same |
| Header cart and side cart | Lite has no side cart | With the PRO side cart on: the Storefront header cart opens the side cart |
| Order received page header | Not applicable | Resets margin and padding of the page header |
| Child themes | Child themes load the parent theme's compatibility code | Same |
| Storefront specific setting | None | None |

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Storefront header and footer on the checkout page. How the Storefront header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

!["Checkout template" setting in WP Admin > Fluid Checkout > Settings, with the options "Distraction free header and footer" and "Theme's header and footer".](./img/storefront-checkout-template-setting.webp)

## Header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Storefront header cart icon shows on the checkout page with "Theme's header and footer".

With the PRO side cart on, the Storefront header cart opens the side cart. When the side cart is present, PRO hides the Storefront header cart dropdown.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

## Storefront child themes and Storefront Powerpack

Child themes: a child theme of Storefront still gets the Storefront compatibility code, as long as the parent theme folder keeps the slug `storefront`. How Storefront child themes behave on the checkout page is not confirmed. Check a child theme on a staging site before going live.

Storefront Powerpack: with the plugin, the checkout options of Storefront Powerpack are disabled and cannot be enabled again. See [Compatibility with plugin Storefront Powerpack](https://docs.fluidcheckout.com/compatibility/plugins/storefront-powerpack/) for details.

## Colors and buttons

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

## Recommended settings

There is no setting specific to Storefront.

To keep the Storefront header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Storefront sticky add to cart: no compatibility code was found for it. Its behaviour with the plugin is not confirmed. Check it on a staging site before going live.

## Frequently asked questions

### Is Fluid Checkout compatible with the official WooCommerce Storefront theme?

Fluid Checkout has compatibility code for the Storefront theme. Lite adjusts the checkout container and the coupon apply button. With the PRO side cart on, the Storefront header cart opens the side cart.

### Does Fluid Checkout work with Storefront child themes?

A child theme of Storefront still gets the Storefront compatibility code, as long as the parent theme folder keeps the slug storefront. How Storefront child themes behave on the checkout page is not confirmed. Check a child theme on a staging site before going live.

### Can I keep the Storefront header and footer on the checkout page?

Yes. Go to WP Admin > Fluid Checkout > Settings and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Does Fluid Checkout work alongside Storefront Powerpack?

With the plugin, the checkout options of Storefront Powerpack are disabled and cannot be enabled again. See Compatibility with plugin Storefront Powerpack for details.

### Can I customize Storefront checkout colors without writing CSS?

Yes, with PRO. The Design editor lets you change checkout colors and button styles without writing CSS. Developers can also change button styles with CSS.
