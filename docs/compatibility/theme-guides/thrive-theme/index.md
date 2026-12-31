---
title: "Thrive Theme Builder Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Thrive Theme Builder. See how Lite shows its header and footer and adjusts checkout styles, and what PRO adds."
sidebar_label: "Thrive Theme"
slug: /themes/thrive-theme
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
        "name": "Is compatibility with Thrive Theme Builder included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Thrive Theme Builder since Lite 2.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Thrive Theme Builder since PRO 1.8.0."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with Thrive Theme Builder?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when Thrive Theme Builder, or a child theme of it, is active. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show Thrive Theme Builder's header and footer around the checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Set WP Admin > Fluid Checkout > Settings > \"Checkout\" > \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\". For the PRO cart, use \"Cart\" > \"Header and footer template\", which defaults to \"Theme's header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "What happens to Thrive Theme Builder's quantity buttons in PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO removes Thrive Theme Builder's minus and plus quantity buttons when \"Enable cart page optimizations\" is on. This applies to all pages, not only the cart page."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for Thrive Theme Builder?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "There is no separate right-to-left stylesheet for Thrive Theme Builder in Lite or PRO. Both load the normal stylesheet."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code work with a child theme of Thrive Theme Builder?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The compatibility code loads automatically when the parent theme or the active child theme is in the folder thrive-theme."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Thrive Theme Builder for WooCommerce

Fluid Checkout has compatibility code for Thrive Theme Builder by Thrive Themes, available since Lite 2.5.0. It can display Thrive Theme Builder's header and footer around the checkout and adjusts the checkout layout and form fields. Fluid Checkout PRO adds styles for the cart and order pages with Thrive Theme Builder.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Thrive Theme Builder

The compatibility code loads automatically when Thrive Theme Builder, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite): Lite makes these changes:

- Stops the plugin from adding its own container class
- Places Thrive Theme Builder's header before the checkout content and Thrive Theme Builder's footer after it, when the checkout uses Thrive Theme Builder's header and footer
- When "Checkout template" is set to "Theme's header and footer", sets the width of the content from Thrive Theme Builder's content width and adds padding on both sides
- When "Checkout template" is set to "Theme's header and footer", sets whether Thrive Theme Builder's header appears in front of or behind other elements

Checkout styles (Lite): Lite makes these changes:

- Sets the height, left padding, corner rounding and border of form fields
- Uses Thrive Theme Builder's color for the accent color of form fields
- Removes padding from the terms and conditions checkbox text

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with Thrive Theme Builder's header and footer.](./img/thrive-theme-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout and styles | Yes | Same, PRO includes all Lite features |
| Cart header and footer | No dedicated compatibility code | Places Thrive Theme Builder's header and footer around the PRO cart when the cart uses Thrive Theme Builder's header and footer |
| Cart styles | No dedicated compatibility code | Reuses the checkout layout styles on the cart and adjusts cart table text on smaller screens |
| Quantity buttons | No dedicated compatibility code | Removes Thrive Theme Builder's minus and plus quantity buttons when "Enable cart page optimizations" is on |
| Order received page and order details | No dedicated compatibility code | Adjusts the customer information title and the sizing of some sections |

## Cart and order pages in PRO

PRO places the same Thrive Theme Builder header and footer around the PRO cart when the cart uses Thrive Theme Builder's header and footer. The cart has a separate setting for this, WP Admin > Fluid Checkout > Settings > "Cart" > "Header and footer template". Its default is "Theme's header and footer".

On the cart, PRO reuses the checkout styles for content width and Thrive Theme Builder's header. On screens up to 768 pixels wide, PRO adjusts the text weight and size in the cart table.

![PRO cart page with Thrive Theme Builder active.](./img/thrive-theme-pro-cart-page.webp)

When "Enable cart page optimizations" is on, PRO removes Thrive Theme Builder's minus and plus quantity buttons. This setting is on by default.

On the order received page and in order details, PRO adjusts the customer information title and the sizing of some order sections.

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

To keep Thrive Theme Builder's header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Open "Checkout".
3. Set "Checkout template" to "Theme's header and footer".
4. Save the changes.

Check how Thrive Theme Builder's header and footer look on the checkout page on a staging site before going live.

## Recommended settings

No setting is specific to Thrive Theme Builder. The compatibility code loads automatically.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Cart optimizations" | "Enable cart page optimizations" | On |
| "Cart" | "Header and footer template" | "Theme's header and footer" |

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above.

Before going live: on a staging site, check the form fields at checkout with both "Checkout template" options. With PRO, check the cart on desktop and mobile, including the quantity fields, and check the order received page and order details. If the site uses a child theme, repeat the same checks with that child theme active. Tell the client that enabling PRO cart page optimizations also removes Thrive Theme Builder's quantity buttons on other pages.

## Known issues

- Theme header and footer: the compatibility code does not add Thrive Theme Builder's header and footer around the checkout or the PRO cart when Thrive Theme Builder cannot display those sections. Check the header and footer on a staging site before going live.
- Quantity buttons: when "Enable cart page optimizations" is on, PRO removes Thrive Theme Builder's minus and plus quantity buttons without limiting this change to the cart page. Check the quantity fields on the product, cart and checkout pages on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Thrive Theme Builder included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Thrive Theme Builder since Lite 2.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Thrive Theme Builder since PRO 1.8.0.

### Do I need to turn on compatibility with Thrive Theme Builder?

No. The compatibility code loads automatically when Thrive Theme Builder, or a child theme of it, is active. There is no admin setting that turns it on or off.

### How do I show Thrive Theme Builder's header and footer around the checkout?

Set WP Admin > Fluid Checkout > Settings > "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". For the PRO cart, use "Cart" > "Header and footer template", which defaults to "Theme's header and footer".

### What happens to Thrive Theme Builder's quantity buttons in PRO?

PRO removes Thrive Theme Builder's minus and plus quantity buttons when "Enable cart page optimizations" is on. This applies to all pages, not only the cart page.

### Are there right-to-left styles for Thrive Theme Builder?

There is no separate right-to-left stylesheet for Thrive Theme Builder in Lite or PRO. Both load the normal stylesheet.

### Does this compatibility code work with a child theme of Thrive Theme Builder?

Yes. The compatibility code loads automatically when the parent theme or the active child theme is in the folder thrive-theme.
