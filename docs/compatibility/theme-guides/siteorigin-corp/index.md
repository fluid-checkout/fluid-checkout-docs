---
title: "SiteOrigin Corp Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for SiteOrigin Corp by SiteOrigin. See how Lite and PRO use the theme colors and adjust checkout and cart styles."
sidebar_label: "SiteOrigin Corp"
slug: /themes/siteorigin-corp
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
        "name": "Is compatibility with SiteOrigin Corp included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for SiteOrigin Corp since Lite 3.1.9. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for SiteOrigin Corp since PRO 2.1.8."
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
        "name": "Does the checkout adjust to the theme's sticky header?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when \"Checkout template\" is set to \"Theme's header and footer\" and the theme's sticky header is enabled. The theme's sticky header is disabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show the theme's header and footer around the checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Set WP Admin > Fluid Checkout > Settings > \"Checkout\" > \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\". For the PRO cart, use \"Cart\" > \"Cart optimizations\" > \"Header and footer template\", which defaults to \"Theme's header and footer\"."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. There is no separate right-to-left stylesheet for this theme in Lite or PRO, and both load the normal stylesheet."
        }
      },
      {
        "@type": "Question",
        "name": "Which theme colors does the compatibility code read?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It reads the accent, border, heading and text colors from the theme settings. The fallback colors are #f14e4e for the accent, #d6d6d6 for borders, #2d2d2d for product links on the PRO cart and #626262 when hovering over those links. It does not read colors stored only in the theme's older settings option."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with SiteOrigin Corp Theme for WooCommerce

Fluid Checkout has compatibility code for SiteOrigin Corp by SiteOrigin, available since Lite 3.1.9. It uses the theme's colors for the checkout and adjusts the checkout for the theme's sticky header. Fluid Checkout PRO adds styles for the cart page and order details.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off. The parent theme or child theme folder must be named `siteorigin-corp`.

Checkout layout (Lite): Lite leaves out its own container class on the checkout.

Colors, fields and buttons (Lite): Lite uses the theme's accent color for accents and for primary and secondary buttons. The buttons have white text. Lite also uses the theme's border color for form fields, which have square corners. Lite uses the colors saved in the theme settings and does not read colors stored only in the theme's older settings option.

Sticky checkout elements (Lite): Lite positions the sticky progress bar and sidebar relative to the theme's header only when "Checkout template" is set to "Theme's header and footer" and the theme's sticky header is enabled. The theme's sticky header is disabled by default.

Shipping address and widgets (Lite): Lite removes the bottom margin of the shipping address and of the last paragraph in widget areas. It also adjusts dropdown fields.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout using the theme's colors for buttons and form fields.](./img/siteorigin-corp-checkout-theme-colors.webp)

![Checkout with the theme's header and footer and the sticky header enabled.](./img/siteorigin-corp-checkout-sticky-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout and styles | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated compatibility code | Adjusts the sticky cart sidebar for the theme's sticky header and uses the theme's colors for product links |
| Order details | No dedicated compatibility code | Adjusts spacing and makes the order total bold |

## Cart and order pages in PRO

PRO adjusts the sticky cart sidebar when the cart uses the theme's header and footer and the theme's sticky header is enabled. The theme's sticky header is disabled by default.

On the cart page, PRO uses the theme's heading color for product links and the theme's text color when customers hover over those links. PRO also sets cart table text to normal capitalization.

![PRO cart page with the theme active.](./img/siteorigin-corp-pro-cart-page.webp)

In order details, PRO adjusts the spacing of:

- Gift messages
- The payment method
- Bank details

PRO also makes the order total bold in order details.

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings > "Checkout" controls the header and footer on the checkout page. It has two options:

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
| "Cart" > "Cart optimizations" | "Header and footer template" | "Theme's header and footer" |

For the checkout header and footer, use "Checkout" > "Checkout template", as described above.

The theme's sticky header is disabled by default.

Before going live: on a staging site, check the colors, buttons and form fields at checkout with both "Checkout template" options. If your theme uses a sticky header, check the sticky checkout elements and, with PRO, the cart sidebar. With PRO, also check order details. If the site uses a child theme, repeat these checks with that child theme active.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with SiteOrigin Corp included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for SiteOrigin Corp since Lite 3.1.9. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for SiteOrigin Corp since PRO 2.1.8.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout adjust to the theme's sticky header?

Yes, when "Checkout template" is set to "Theme's header and footer" and the theme's sticky header is enabled. The theme's sticky header is disabled by default.

### How do I show the theme's header and footer around the checkout?

Set WP Admin > Fluid Checkout > Settings > "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". For the PRO cart, use "Cart" > "Cart optimizations" > "Header and footer template", which defaults to "Theme's header and footer".

### Are there right-to-left styles for this theme?

No. There is no separate right-to-left stylesheet for this theme in Lite or PRO, and both load the normal stylesheet.

### Which theme colors does the compatibility code read?

It reads the accent, border, heading and text colors from the theme settings. The fallback colors are #f14e4e for the accent, #d6d6d6 for borders, #2d2d2d for product links on the PRO cart and #626262 when hovering over those links. It does not read colors stored only in the theme's older settings option.
