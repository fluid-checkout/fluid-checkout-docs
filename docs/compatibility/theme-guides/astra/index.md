---
title: "Astra Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Astra and the Astra Pro add-on. See how it handles Astra Pro checkout options, checkout fields and the PRO side cart."
sidebar_label: "Astra"
slug: /themes/astra
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with both Astra Free and Astra Pro?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Astra and for the Astra Pro add-on. Lite adjusts the checkout layout and field styles for Astra, and turns off Astra Pro checkout options that conflict with it."
      }
    },
    {
      "@type": "Question",
      "name": "Should I turn off Astra Pro's two-step checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No, you do not need to. The plugin turns off or resets the Astra Pro checkout options that conflict with it automatically, including two step checkout and the checkout layout type."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout inherit Astra's global colors and typography?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Partly. The field accent color uses the Astra global color. Whether other Astra colors and the Astra typography carry over to the checkout is not confirmed. Check them on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "Does Astra's off-canvas mini cart work alongside Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With the PRO side cart on, the Astra header cart opens the side cart, and Astra's own cart display does not open. See Side cart for more on the header cart. Without the PRO side cart, how the Astra mini cart behaves is not confirmed. Check it on a staging site before going live."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Astra Theme for WooCommerce

Fluid Checkout has compatibility code for the Astra theme by Brainstorm Force and for the Astra Pro add-on. Lite adjusts the checkout layout and field styles for Astra, and turns off Astra Pro checkout options that conflict with it. With the PRO side cart on, the Astra header cart opens the side cart. This page covers what the compatibility code does, the difference between Lite and PRO, and the settings that matter.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Astra and Astra Pro

Checkout layout (Lite):

- Shipping fields: Lite removes the shipping fields that Astra adds inside the billing section.
- Container: Lite does not add the theme container class on the checkout page.

Field styling (Lite):

- Lite sets the Astra field height and padding.
- Lite uses the Astra global color  `--ast-global-color-1`  as the field accent color.
- Styles adjust coupon messages, because Astra styles notices as banners.
- Styles also adjust shipping methods, step titles and Select2 fields.

Astra Pro checkout options (Lite): Lite turns off or resets Astra Pro checkout options that conflict with it:

- "Checkout Form Width" and the checkout layout type are set back to their defaults.
- "Two Step Checkout", "Display Apply Coupon Field" and "Persistent Checkout Form Data" are turned off.
- "Display Order Note" is set to show, and the order notes option of the plugin takes precedence.
- The order summary background color and the payment option content background color are cleared.
- Astra Pro modern input styles and labels shown as placeholders are handled with their own scripts.

Child themes: a child theme of Astra still gets the Astra compatibility code, as long as the parent theme folder keeps the slug `astra`.

![Desktop checkout with the Astra theme, showing the checkout steps and the order summary.](./img/astra-checkout-desktop.webp)

![Mobile checkout with the Astra theme.](./img/astra-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout and field styling | Removes the Astra shipping fields inside the billing section, sets the Astra field variables, uses the Astra global color as the field accent color | Same, from Lite code |
| Astra Pro checkout options | Turned off or reset automatically | Same, plus PRO turns off Astra Pro cart options: modern cart layout, sticky cart totals, ajax cart quantity and cart upsells |
| Astra quantity buttons | Not handled by Lite | PRO removes the Astra quantity button script on the checkout and cart when the edit cart or cart page features are on |
| Header cart and side cart | Lite has no side cart | With the PRO side cart on: the Astra header cart opens the side cart, and Astra's own cart display does not open |
| Astra specific setting | None | None |

## Astra Pro checkout options

The plugin turns off or resets the Astra Pro checkout options listed above automatically. You do not need to turn them off yourself. Whether Astra still shows these options in the Customizer as set is not confirmed. Check it on a staging site before going live.

![Astra Pro Customizer WooCommerce checkout panel, whose checkout options are overridden by the plugin.](./img/astra-pro-customizer-woocommerce-checkout.webp)

## Header cart and the PRO side cart

The side cart is a PRO feature and is off by default. The Astra header cart icon shows on the checkout page with "Theme's header and footer".

With the PRO side cart on, the Astra header cart opens the side cart. Astra's flyout requirement, header cart click actions and "Slide In Cart" add to cart action are overridden, so Astra's own cart display does not open.

For the side cart settings and the header cart behaviour with other themes, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

![Side cart opened from the Astra header cart icon, with PRO active and the side cart on.](./img/astra-pro-side-cart-header-cart.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Astra header and footer on the checkout page. How the Astra header and footer look on the checkout page is not confirmed. Check it on a staging site before going live.

## Colors and buttons

The field accent color uses the Astra global color `--ast-global-color-1`. Whether other Astra colors and the Astra typography carry over to the checkout is not confirmed. Check them on a staging site before going live.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

## Recommended settings

There is no setting specific to Astra. The Astra and Astra Pro compatibility code runs automatically.

To keep the Astra header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Elementor with Astra: no Astra specific code for Elementor was found. How Astra, Elementor and the plugin work together is not confirmed. Check it on a staging site before going live. For Elementor itself, see  [Compatibility with plugin Elementor](https://docs.fluidcheckout.com/compatibility/plugins/elementor/) .

## Frequently asked questions

### Is Fluid Checkout compatible with both Astra Free and Astra Pro?

Fluid Checkout has compatibility code for Astra and for the Astra Pro add-on. Lite adjusts the checkout layout and field styles for Astra, and turns off Astra Pro checkout options that conflict with it.

### Should I turn off Astra Pro's two-step checkout?

No, you do not need to. The plugin turns off or resets the Astra Pro checkout options that conflict with it automatically, including two step checkout and the checkout layout type.

### Does Fluid Checkout inherit Astra's global colors and typography?

Partly. The field accent color uses the Astra global color. Whether other Astra colors and the Astra typography carry over to the checkout is not confirmed. Check them on a staging site before going live.

### Does Astra's off-canvas mini cart work alongside Fluid Checkout?

With the PRO side cart on, the Astra header cart opens the side cart, and Astra's own cart display does not open. See [Side cart](https://fluidcheckout.com/docs/feature-side-cart/) for more on the header cart. Without the PRO side cart, how the Astra mini cart behaves is not confirmed. Check it on a staging site before going live.
