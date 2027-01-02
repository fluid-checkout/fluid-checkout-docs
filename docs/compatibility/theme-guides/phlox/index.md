---
title: "Phlox Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Phlox. See how Lite adapts the checkout container, fields and payment labels, and what PRO adds for the cart page."
sidebar_label: "Phlox"
slug: /themes/phlox
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Phlox theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Phlox since Lite 1.4.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Phlox since PRO 2.1.5."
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
      "name": "Does the checkout field accent use the theme's color?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Lite uses a fixed blue accent color, #5897fb. It does not read a custom color from the theme."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the theme's header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Checkout\", and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "Does this page cover Phlox Pro?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This compatibility code is for the theme folder phlox. Phlox Pro, in the folder phlox-pro, has separate compatibility files."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Phlox Theme for WooCommerce

Fluid Checkout has compatibility code for the Phlox theme, available since Lite 1.4.0. Fluid Checkout adapts the checkout container, fields and payment method labels to Phlox. Fluid Checkout PRO adds matching changes for the cart page. This page covers Phlox in the theme folder phlox. Phlox Pro, in the folder phlox-pro, has separate compatibility files. Phlox Core Elements is a companion plugin with its own guide: [Phlox Core Elements compatibility](https://docs.fluidcheckout.com/compatibility/plugins/phlox-core-elements/).

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- Lite stops adding its own container class.
- When the checkout uses the theme's header and footer, Lite adds the theme's container classes.

Checkout scripts (Lite): when the checkout uses the theme's header and footer, Lite unloads two theme scripts on the checkout. It does not unload them on the order received or order pay pages.

Form fields (Lite):

- Lite sets the checkout field height, left padding, border color and the spacing of the password validation check mark.
- Lite uses a fixed blue accent color, #5897fb. It does not read a custom color from the theme.
- Lite removes the maximum width from checkout form controls and adjusts the padding of Select2 dropdowns.

Content and payment methods (Lite): the styles add side padding on small screens and place the theme's background image layer behind the checkout content. They also adjust the line height of payment method labels.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the theme's header and footer.](./img/phlox-checkout-theme-header.webp)

![Mobile checkout with the theme active.](./img/phlox-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, scripts, fields and content | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Stops adding the cart container class, and adds the same theme container classes when the cart uses the theme's header and footer |
| Cart styles | No dedicated cart styles | Reuses the Lite form field and content area styles on the cart page |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. No dedicated side cart compatibility |
| Order details | No dedicated order styles | No dedicated order details compatibility |

## Cart page in PRO

PRO stops adding its own cart container class. When the cart uses the theme's header and footer, PRO adds the same theme container classes as the checkout.

PRO reuses the Lite form field styles and content area styles on the cart page. PRO does not unload the theme scripts on the cart page.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the theme active, with PRO.](./img/phlox-pro-cart-page.webp)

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

The theme container changes apply only when the checkout or cart uses the theme's header and footer. The script changes apply only on checkout with the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

## Known issues

- Side cart: the PRO side cart is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Phlox theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Phlox since Lite 1.4.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Phlox since PRO 2.1.5.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout field accent use the theme's color?

No. Lite uses a fixed blue accent color, #5897fb. It does not read a custom color from the theme.

### How do I keep the theme's header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Does this page cover Phlox Pro?

This compatibility code is for the theme folder phlox. Phlox Pro, in the folder phlox-pro, has separate compatibility files.
