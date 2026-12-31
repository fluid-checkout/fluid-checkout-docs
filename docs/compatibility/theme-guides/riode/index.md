---
title: "Riode Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Riode theme. See how Lite adjusts the checkout and how PRO handles the cart and the theme's quantity buttons."
sidebar_label: "Riode"
slug: /themes/riode
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify(
  {
    "@context": "https://schema.org",
    "@type": "FAQPage",
    "mainEntity": [
      {
        "@type": "Question",
        "name": "Is compatibility with Riode included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Riode since Lite 1.4.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Riode since PRO 2.0.3."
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
        "name": "How do I use the theme's container at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Set WP Admin > Fluid Checkout > Settings > \"Checkout\" > \"Checkout template\" to \"Theme's header and footer\". Lite then adds the theme's container class to the content section. The default is \"Distraction free header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "Why are the theme's quantity buttons still shown?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With Lite only, the compatibility code does not remove them. PRO removes them on the cart when \"Enable cart page optimizations\" is on, and at checkout when \"Enable editing cart items at checkout\" is on. Editing cart items at checkout is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, in Lite, which has a right-to-left stylesheet for this theme."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_theme_riode controls the Lite compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Riode Theme for WooCommerce

Fluid Checkout has compatibility code for Riode by D-THEMES, available since Lite 1.4.1. It adjusts the checkout container, form fields, coupon field and payment methods. Fluid Checkout PRO adapts the cart container for Riode and removes the theme's quantity buttons when the related cart settings are on.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout container (Lite): Lite does not add its own container class. When the checkout uses the theme's header and footer, Lite adds the theme's container class to the content section.

Form fields (Lite): Lite sets the height, left padding and border color of form fields. It uses the theme's color for the accent color of form fields and adjusts the spacing of validation checks for alternative dropdown fields.

Checkout styles (Lite): Lite makes these changes:

- Hides extra elements that the theme adds to checkout notice form rows
- Limits the coupon input area to the full available width
- Removes the minimum width of payment method images
- Adjusts the positions of Select2 arrows and clear buttons
- Displays the login area as a block

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme's header and footer.](./img/riode-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout container, form fields and styles | Yes | Same, PRO includes all Lite features |
| Cart container | No dedicated compatibility code | Adds the theme's container class to the cart content when the cart uses the theme's header and footer |
| Quantity buttons on the cart | Does not remove the theme's quantity buttons | Removes the theme's quantity buttons when "Enable cart page optimizations" is on |
| Quantity buttons at checkout | Does not remove the theme's quantity buttons | Removes the theme's quantity buttons when "Enable editing cart items at checkout" is on. This setting is off by default. |

## Cart and quantity buttons in PRO

PRO adds the theme's container class to the cart content when the cart uses the theme's header and footer. The cart has a separate setting for this, WP Admin > Fluid Checkout > Settings > "Cart" > "Header and footer template". Its default is "Theme's header and footer".

PRO removes the theme's quantity buttons in these places:

- On the cart, when "Enable cart page optimizations" is on. This setting is on by default.
- At checkout, when "Enable editing cart items at checkout" is on. This setting is off by default.

![PRO cart page showing quantity fields with the theme active.](./img/riode-pro-cart-quantity.webp)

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

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Cart optimizations" | "Enable cart page optimizations" | On |
| "Cart" | "Header and footer template" | "Theme's header and footer" |
| "Checkout" > "Cart items" | "Enable editing cart items at checkout" | Off |

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above.

Before going live: on a staging site, check the form fields, coupon field and payment methods at checkout with both "Checkout template" options. With PRO, check the cart and change quantities on the cart and, if customers can edit cart items at checkout, at checkout. If the site uses a child theme, repeat the same checks with that child theme active. When handing over the site, tell the client that turning on "Enable editing cart items at checkout", which is off by default, also removes the theme's quantity buttons at checkout.

## Known issues

- Quantity buttons in Lite: with Lite only, the compatibility code for this theme does not remove the theme's quantity buttons. Check the quantity fields on a staging site before going live.
- Quantity buttons in PRO: PRO removes the theme's quantity buttons only on the cart and at checkout, under the conditions described above. Check the quantity buttons with your settings on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Riode included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Riode since Lite 1.4.1. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Riode since PRO 2.0.3.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### How do I use the theme's container at checkout?

Set WP Admin > Fluid Checkout > Settings > "Checkout" > "Checkout template" to "Theme's header and footer". Lite then adds the theme's container class to the content section. The default is "Distraction free header and footer".

### Why are the theme's quantity buttons still shown?

With Lite only, the compatibility code does not remove them. PRO removes them on the cart when "Enable cart page optimizations" is on, and at checkout when "Enable editing cart items at checkout" is on. Editing cart items at checkout is off by default.

### Are there right-to-left styles for this theme?

Yes, in Lite, which has a right-to-left stylesheet for this theme.

### Can a developer turn off the compatibility code for this theme?

Yes. The developer filter fc_enable_compat_theme_riode controls the Lite compatibility code and is enabled by default.
