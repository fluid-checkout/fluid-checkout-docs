---
title: "PopularFX Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the PopularFX theme. See how it adjusts checkout field sizes and dropdown styles, and which editions include them."
sidebar_label: "PopularFX"
slug: /themes/popularfx
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the PopularFX theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite, which adjusts checkout field sizes and dropdown styles for PopularFX. Fluid Checkout PRO includes all Lite features and has no dedicated compatibility code for PopularFX."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme is active. There is no admin setting that turns it on or off."
      }
    },
    {
      "@type": "Question",
      "name": "Does the plugin change the theme's colors or fonts?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code adjusts field sizes and dropdown styles. It does not set colors or fonts specific to this theme."
      }
    },
    {
      "@type": "Question",
      "name": "Do the styles apply in right-to-left languages?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. When the site language is right-to-left, the plugin uses a right-to-left version of the same styles."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO add anything for the cart or order pages with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO has no dedicated compatibility code for this theme. Neither Lite nor PRO has dedicated styles for this theme on the cart, order pay or thank you pages."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with PopularFX Theme for WooCommerce

Fluid Checkout has compatibility code for the PopularFX theme by Pagelayer. Lite adjusts checkout field sizes and dropdown styles to suit PopularFX. These changes affect styling only, and Fluid Checkout PRO includes them.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme is active. There is no admin setting that turns this compatibility on or off.

Lite makes these changes to the checkout fields:

- Sets the field height to 40px.
- Sets the left padding to 10px.
- Sets the border radius to 3px.
- Positions the validation check mark on password fields.

![Desktop checkout with the theme active, showing address fields and the country dropdown.](./img/popularfx-checkout-desktop.webp)

## Dropdown styles and right-to-left languages

Lite adjusts the Select2 dropdowns used for fields such as country and state:

- Sets the inner padding of the displayed selection.
- Removes extra padding from single-select dropdowns.
- Positions the clear button.

When the site language is right-to-left, the plugin uses a right-to-left version of the same styles.

![Mobile checkout with the theme active.](./img/popularfx-checkout-mobile.webp)

![Right-to-left checkout with the theme active.](./img/popularfx-checkout-rtl.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout field sizes | Adjusts height, left padding, border radius and password validation spacing | Same, PRO includes all Lite features |
| Dropdown styles | Adjusts Select2 dropdowns | Same |
| Right-to-left languages | Uses a right-to-left version of the styles | Same |
| Dedicated cart, order pay and thank you page styles | None | None |

PRO has no dedicated compatibility code for this theme.

## Colors, fonts and theme settings

The compatibility code affects styling only. It does not change the theme's own options, PHP templates or scripts, and it does not set colors or fonts specific to this theme.

To change checkout colors yourself, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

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

## Known issues

- Child themes: a child theme loads the parent theme's compatibility PHP. Check the checkout, including the dropdowns, on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the PopularFX theme included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite, which adjusts checkout field sizes and dropdown styles for PopularFX. Fluid Checkout PRO includes all Lite features and has no dedicated compatibility code for PopularFX.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme is active. There is no admin setting that turns it on or off.

### Does the plugin change the theme's colors or fonts?

No. The compatibility code adjusts field sizes and dropdown styles. It does not set colors or fonts specific to this theme.

### Do the styles apply in right-to-left languages?

Yes. When the site language is right-to-left, the plugin uses a right-to-left version of the same styles.

### Does PRO add anything for the cart or order pages with this theme?

PRO has no dedicated compatibility code for this theme. Neither Lite nor PRO has dedicated styles for this theme on the cart, order pay or thank you pages.
