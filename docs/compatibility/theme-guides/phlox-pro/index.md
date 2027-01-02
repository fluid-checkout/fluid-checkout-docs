---
title: "Phlox Pro Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Phlox Pro by averta. See how Lite and PRO adapt the checkout container, fields, payment and shipping options."
sidebar_label: "Phlox Pro"
slug: /themes/phlox-pro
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
        "name": "Is compatibility with Phlox Pro included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Phlox Pro since Lite 1.5.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Phlox Pro since PRO 2.1.6."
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
        "name": "Does the checkout accent color follow my theme colors?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The accent color for this theme is a fixed blue, #5897fb, and does not follow the color settings in the theme."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover the free Phlox theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The free Phlox theme has separate compatibility code. See the guide for that separate free theme, Phlox compatibility."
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
          "text": "Yes, in both Lite and PRO. Both load the right-to-left stylesheet for this theme on right-to-left sites. The additional PRO stylesheet for the cart page has no right-to-left version, so PRO loads its normal version."
        }
      },
      {
        "@type": "Question",
        "name": "Which theme scripts are removed at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the checkout page with the theme's header and footer, Lite removes the theme scripts auxin-plugins and auxin-scripts. It does not remove them on the order received or order pay pages, or with the distraction free header and footer."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Phlox Pro Theme for WooCommerce

Fluid Checkout has compatibility code for Phlox Pro by averta, available since Lite 1.5.2. It adapts the checkout container, fields and payment options to this theme. Fluid Checkout PRO adds changes to the cart container. This page does not cover the separate free Phlox theme.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off. The parent theme or child theme folder must be named `phlox-pro`.

Checkout layout (Lite): Lite leaves out its own container class. When "Checkout template" is set to "Theme's header and footer", Lite uses the theme's container for the checkout content.

Colors and fields (Lite): Lite uses a fixed blue accent color, #5897fb. This color does not follow the color settings in the theme. Lite also sets the height, left padding and border of form fields and removes their maximum width.

Checkout styles (Lite): Lite makes these changes:

- Adds side padding to the content on small screens
- Adjusts payment and shipping radio buttons
- Adjusts dropdown fields
- Sets the font size of the place order button

- Hides the validation message element in invalid form rows

Theme scripts (Lite): on the checkout page, when "Checkout template" is set to "Theme's header and footer", Lite removes two of the theme's scripts. Lite keeps these scripts on the order received and order pay pages, and when the checkout uses "Distraction free header and footer". Check the checkout, including the theme's header and footer, on a staging site before going live.

If your site uses the separate free Phlox theme, see its guide, [Phlox compatibility](https://docs.fluidcheckout.com/compatibility/themes/phlox/). Phlox Core Elements is a companion plugin with its own guide: [Phlox Core Elements compatibility](https://docs.fluidcheckout.com/compatibility/plugins/phlox-core-elements/). For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the default distraction free header and footer.](./img/phlox-pro-checkout-distraction-free.webp)

![Checkout with the theme's header and footer.](./img/phlox-pro-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout and styles | Yes | Same, PRO includes all Lite features |
| Cart container | No dedicated compatibility code | Leaves out its own container class and uses the theme's container when the cart uses the theme's header and footer |
| Cart styles for this theme | No dedicated compatibility code | Do not apply in version 5.1.1 |

## Cart page in PRO

PRO leaves out its own container class on the cart page. When the cart uses the theme's header and footer, PRO uses the theme's container.

In version 5.1.1, the PRO styles for the cart page with this theme do not apply. See Known issues below.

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

Before going live: on a staging site, check the form fields, payment options and shipping options at checkout with both "Checkout template" options. With PRO, check the cart page. If the site uses a child theme, repeat these checks with that child theme active.

## Known issues

- Cart styles in PRO: in version 5.1.1, the PRO cart styles for this theme do not apply. The PRO changes to the cart container still apply. Check the PRO cart page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Phlox Pro included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Phlox Pro since Lite 1.5.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Phlox Pro since PRO 2.1.6.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout accent color follow my theme colors?

No. The accent color for this theme is a fixed blue, #5897fb, and does not follow the color settings in the theme.

### Does this compatibility code cover the free Phlox theme?

No. The free Phlox theme has separate compatibility code. See the guide for that separate free theme, [Phlox compatibility](https://docs.fluidcheckout.com/compatibility/themes/phlox/).

### How do I show the theme's header and footer around the checkout?

Set WP Admin > Fluid Checkout > Settings > "Checkout" > "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer". For the PRO cart, use "Cart" > "Cart optimizations" > "Header and footer template", which defaults to "Theme's header and footer".

### Are there right-to-left styles for this theme?

Yes, in both Lite and PRO. Both load the right-to-left stylesheet for this theme on right-to-left sites. The additional PRO stylesheet for the cart page has no right-to-left version, so PRO loads its normal version.

### Which theme scripts are removed at checkout?

On the checkout page with the theme's header and footer, Lite removes the theme scripts auxin-plugins and auxin-scripts. It does not remove them on the order received or order pay pages, or with the distraction free header and footer.
