---
title: "Orchid Store Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Orchid Store by themebeez. See how Lite adapts checkout colors and fields, and what PRO adds on the cart page."
sidebar_label: "Orchid Store"
slug: /themes/orchid-store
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
        "name": "Is compatibility with Orchid Store included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Orchid Store since Lite 1.4.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Orchid Store since PRO 1.5.0."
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
        "name": "Which color is used as the accent color?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The theme's \"Secondary Color\" setting in the WordPress Customizer sets the accent color. Its default is #E26143."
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
          "text": "Yes, in both Lite and PRO. Both load the right-to-left stylesheet for this theme on right-to-left sites. The additional PRO stylesheet for the order pay page has no right-to-left version, so PRO loads its normal version."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_theme_orchid-store controls the Lite compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Orchid Store Theme for WooCommerce

Fluid Checkout has compatibility code for Orchid Store by themebeez, available since Lite 1.4.2. It uses the theme's secondary color as the accent color and adjusts the checkout layout and form fields. Fluid Checkout PRO adds compatibility for the cart page and the order pay page.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off. The parent theme or child theme folder must be named `orchid-store`.

Checkout layout (Lite): Lite leaves out its own container class. Lite uses the theme's container for the checkout content only when "Checkout template" is set to "Theme's header and footer". The default is "Distraction free header and footer".

Colors and fields (Lite): Lite uses the theme's "Secondary Color" setting in the WordPress Customizer as the accent color. The default of "Secondary Color" is #E26143. Lite also sets the height, left padding and border of form fields.

Checkout styles (Lite): Lite makes these changes:

- Removes padding, border and shadow from additional notes
- Makes payment boxes inherit the text color
- Removes borders from substep titles
- Makes billing fields transparent
- Adjusts spacing in dropdown fields

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the default distraction free header and footer.](./img/orchid-store-checkout-distraction-free.webp)

![Checkout with the theme's header and footer.](./img/orchid-store-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout and styles | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated compatibility code | Uses the theme's container when the PRO cart page uses the theme's header and footer and "Enable cart page optimizations" is on |
| Order pay page | No dedicated compatibility code | Uses the same payment box color as the checkout |

## Cart and order pay pages in PRO

PRO uses the theme's container for the cart content when the PRO cart page uses the theme's header and footer. This requires "Enable cart page optimizations", which is on by default.

![PRO cart page with the theme active.](./img/orchid-store-pro-cart-page.webp)

On the order pay page, PRO makes payment boxes inherit the text color, as on the checkout page.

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

Before going live: on a staging site, check the accent color and form fields at checkout with both "Checkout template" options. With PRO, check the cart page and the order pay page. If the site uses a child theme, repeat these checks with that child theme active.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Orchid Store included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Orchid Store since Lite 1.4.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Orchid Store since PRO 1.5.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Which color is used as the accent color?

The theme's "Secondary Color" setting in the WordPress Customizer sets the accent color. Its default is #E26143.

### How do I show the theme's header and footer around the checkout?

Set WP Admin > Fluid Checkout > Settings > "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". For the PRO cart, use "Cart" > "Cart optimizations" > "Header and footer template", which defaults to "Theme's header and footer".

### Are there right-to-left styles for this theme?

Yes, in both Lite and PRO. Both load the right-to-left stylesheet for this theme on right-to-left sites. The additional PRO stylesheet for the order pay page has no right-to-left version, so PRO loads its normal version.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_enable_compat_theme_orchid-store controls the Lite compatibility code and is enabled by default.
