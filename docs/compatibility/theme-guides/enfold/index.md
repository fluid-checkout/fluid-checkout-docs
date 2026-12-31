---
title: "Enfold Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Enfold. See how Lite and PRO adjust checkout colors, fonts and the cart. The PRO side cart is off by default."
sidebar_label: "Enfold"
slug: /themes/enfold
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Enfold theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Enfold since Lite 1.6.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Enfold since PRO 1.8.1."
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
      "name": "Does the checkout use the theme's colors and fonts?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite reads the field text, background, border and accent colors and the font from the theme, with fallbacks."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's header cart open the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the side cart on, the theme's header cart link opens the side cart. The side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Can a theme template override the templates Fluid Checkout provides for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default. Then a theme file can override the Fluid Checkout templates for this theme."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Enfold Theme for WooCommerce

Fluid Checkout has compatibility code for the Enfold theme, available since Lite 1.6.1. Lite provides checkout header and footer templates for Enfold that add the theme's page structure. Lite also takes checkout field colors and fonts from Enfold's settings. Fluid Checkout PRO adds matching changes for the cart, order pages and side cart. The PRO side cart is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout page structure (Lite): Lite provides header and footer templates for the checkout page that add the theme's HTML and body classes and its page wrapper.

Theme colors and fonts (Lite):

- Lite adds the theme's main color class to the checkout wrapper and the login form.
- Lite reads the field text, background, border and accent colors and the font from the theme, with fallbacks.
- Lite sets the checkout field height, left padding, font size and corners for this theme.

Sticky elements (Lite): with the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's header.

Checkout styles (Lite): the styles adjust payment and shipping methods, coupon error messages, order summary variations, widget areas, form field spacing and focus outlines, and Select2 dropdowns. They also adjust My Account content and payment method styles.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout header and footer templates, colors and fonts | Yes | Same, PRO includes all Lite features |
| Cart header and footer templates | No dedicated cart templates | Adds header and footer templates for this theme when the PRO cart uses the distraction free header and footer |
| Theme main color class | On the checkout wrapper and login form | Also on the cart page and the side cart. The PRO side cart is off by default |
| Sticky elements | Sticky progress bar and sidebar, with the theme's header | Same for the cart sidebar |
| Cart, order details and order pay styles | No dedicated styles | Adds styles for cart coupon errors, customer details and item tables on order details, and the order pay layout |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. When on, PRO makes the theme's header cart link open the side cart, and styles side cart buttons, coupon errors and cross sells |

## Cart, order pages and side cart in PRO

When the PRO cart page uses the distraction free header and footer, PRO uses header and footer templates for this theme on the cart page. PRO adds the theme's main color class to the cart page and the side cart. The PRO side cart is off by default.

PRO adds styles for cart coupon errors, customer details and item tables on order details, and the order pay layout.

The side cart is a PRO feature and is off by default. With the side cart on, PRO makes the theme's header cart link open the side cart. PRO also styles side cart buttons, coupon errors and cross sells.

For more about these features, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/) and [Side cart](https://fluidcheckout.com/docs/feature-side-cart/). The PRO side cart is off by default.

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

The PRO cart page uses the setting "Enable cart page optimizations" in WP Admin > Fluid Checkout > Settings > "Cart". It is on by default.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Enfold theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Enfold since Lite 1.6.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Enfold since PRO 1.8.1.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout use the theme's colors and fonts?

Yes. Lite reads the field text, background, border and accent colors and the font from the theme, with fallbacks.

### Does the theme's header cart open the side cart?

With PRO and the side cart on, the theme's header cart link opens the side cart. The side cart is off by default.

### Can a theme template override the templates Fluid Checkout provides for this theme?

Only if a developer enables the fc\_override\_template\_with\_theme\_file filter, which is off by default. Then a theme file can override the Fluid Checkout templates for this theme.
