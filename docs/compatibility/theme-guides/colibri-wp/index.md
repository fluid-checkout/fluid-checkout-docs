---
title: "Colibri WP Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Colibri WP. See how Lite adapts the checkout layout, fields and buttons, and what PRO adds for the cart."
sidebar_label: "Colibri WP"
slug: /themes/colibri-wp
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Colibri WP theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Colibri WP since Lite 4.0.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Colibri WP since PRO 3.0.0."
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
      "name": "When does the checkout use the theme's container?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the checkout uses the theme's header and footer. The default \"Checkout template\" is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "What happens to an empty cart with PRO and this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the cart is empty, PRO does not use the plugin's custom cart page template."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets for the checkout, cart, edit address, order details and order pay pages."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Colibri WP Theme for WooCommerce

Fluid Checkout has compatibility code for the Colibri WP theme by Extend Themes, available since Lite 4.0.0. Fluid Checkout adapts the checkout layout, fields and buttons to Colibri WP. Fluid Checkout PRO adds matching changes for the cart page, the Split design template and order details.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- Lite stops adding its own container class.
- When the checkout uses the theme's header and footer, Lite adds the theme's page content class and wraps the checkout in the theme's boxed container.

Sticky elements (Lite): when the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's sticky navigation, on screens from 1024px wide.

Fields and buttons (Lite):

- Lite sets the checkout field height, left padding and font size, and adjusts field borders and corners.
- Lite uses the theme's main color and its hover variant for primary buttons, and sets the button height, font weight and corners.

Checkout styles (Lite): the styles set the checkout content background, text, labels and shadow. They also adjust the checkout header, notices with icons, coupon, place order and progress bar spacing, the order summary, form fields and dropdowns.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the theme's header and footer.](./img/colibri-wp-checkout-theme-header.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky elements, fields and buttons | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Uses the same container when the cart uses the theme's header and footer, reuses most Lite styles, and adjusts cart actions, the coupon field, cross sell buttons and cart items |
| Empty cart | No dedicated changes | When the cart is empty, does not use the custom cart page template |
| Split design template | No dedicated styles | Adapts the Split design template to the theme's container on the checkout, cart and order pay pages |
| International phone number | No dedicated changes | Adjusts the international phone number field on the checkout and edit address pages |
| Order details | No dedicated order styles | Adjusts customer details, the order overview, bank transfer details, sections, the status bar, the order table and the thank you header |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. No dedicated side cart compatibility |

## Cart page and other pages in PRO

When the cart uses the theme's header and footer, PRO adds the same container as the checkout, and adds the theme's page content class if the cart is not empty. PRO reuses most of the Lite checkout styles on the cart page, and adjusts cart actions, the coupon field, cross sell buttons and cart items.

When the cart is empty, PRO does not use the plugin's custom cart page template.

PRO adapts the Split design template to the theme's container on the checkout, cart and order pay pages. PRO also adjusts the international phone number field on the checkout and edit address pages.

On order details, PRO adjusts customer details, the order overview, bank transfer details, sections, the status bar, the order table and the thank you header.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the theme active, with PRO.](./img/colibri-wp-pro-cart-page.webp)

![Mobile checkout with the theme active.](./img/colibri-wp-checkout-mobile.webp)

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

The theme container and sticky navigation changes apply only when the checkout or cart uses the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only. On the PRO cart page, these changes apply when the cart uses the theme's header and footer.

## Known issues

- Empty cart: with PRO, an empty cart does not use the plugin's custom cart page template. Check the empty cart page on a staging site before going live.
- Side cart: the PRO side cart is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Colibri WP theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Colibri WP since Lite 4.0.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Colibri WP since PRO 3.0.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### When does the checkout use the theme's container?

When the checkout uses the theme's header and footer. The default "Checkout template" is "Distraction free header and footer".

### What happens to an empty cart with PRO and this theme?

When the cart is empty, PRO does not use the plugin's custom cart page template.

### Are there right-to-left styles for this theme?

Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets for the checkout, cart, edit address, order details and order pay pages.
