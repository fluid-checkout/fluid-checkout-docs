---
title: "Page Builder Framework Theme and Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Page Builder Framework theme. See how Lite changes quantity buttons, form fields and dropdowns with this theme."
sidebar_label: "Page Builder Framework"
slug: /themes/page-builder-framework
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
        "name": "What does the compatibility code do for Page Builder Framework?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite removes the theme's quantity buttons and adjusts form fields and dropdowns. PRO applies the same dropdown styles to the PRO cart."
        }
      },
      {
        "@type": "Question",
        "name": "Is Page Builder Framework compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 1.5.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6."
        }
      },
      {
        "@type": "Question",
        "name": "Where does Lite remove the Page Builder Framework quantity buttons?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite removes them from WooCommerce quantity input fields across the site, not only on the checkout or cart."
        }
      },
      {
        "@type": "Question",
        "name": "Which accent color do the form fields use with Page Builder Framework?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite uses the theme's accent color for the form fields."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Page Builder Framework compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Page Builder Framework is the parent theme or the child theme."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for Page Builder Framework?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite has a right-to-left stylesheet for Page Builder Framework, and PRO has a right-to-left stylesheet for its cart."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Page Builder Framework Theme for WooCommerce

Fluid Checkout has compatibility code for the Page Builder Framework theme, available since Lite 1.5.0. Fluid Checkout removes the theme's quantity buttons and adjusts form fields and dropdowns. Fluid Checkout PRO adds its own compatibility code since PRO 2.1.6.

We recommend that you check the quantity fields, form fields and dropdowns on a staging site before going live.

## Compatibility with Page Builder Framework

The compatibility code loads automatically when Page Builder Framework is the parent theme or the child theme.

- Quantity buttons: Lite removes the theme's minus and plus buttons before and after WooCommerce quantity input fields.
- Form fields: Lite sets the height and left padding of form fields and uses the theme's accent color for them.
- Dropdowns: Lite adjusts the spacing of single-selection Select2 dropdowns and the position of their clear button.
- PRO cart: PRO applies the same Select2 dropdown styles to the PRO cart.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with Page Builder Framework, showing form fields and a Select2 dropdown.](./img/page-builder-framework-checkout.webp)

![PRO cart page with Page Builder Framework.](./img/page-builder-framework-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Page Builder Framework | Yes, since 1.5.0 | Included from Lite; additional PRO code since 2.1.6 |
| Quantity buttons, form fields and dropdowns | Yes | Included from Lite |
| Dropdown styles on the PRO cart | No dedicated compatibility code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Page Builder Framework is the parent theme or the child theme.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.

## Known issues

- Quantity buttons outside checkout: Lite removes the theme's quantity buttons everywhere the theme adds them, not only on the checkout or cart. This change does not apply if another function adds the quantity buttons. Check the quantity fields on product pages, the cart and the checkout on a staging site before going live, and tell the client before handover that the theme's quantity buttons are removed across the site.
- Theme folder: the compatibility code loads only when the parent theme or child theme folder keeps its original name, `page-builder-framework`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Page Builder Framework?

Lite removes the theme's quantity buttons and adjusts form fields and dropdowns. PRO applies the same dropdown styles to the PRO cart.

### Is Page Builder Framework compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 1.5.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6.

### Where does Lite remove the Page Builder Framework quantity buttons?

Lite removes them from WooCommerce quantity input fields across the site, not only on the checkout or cart.

### Which accent color do the form fields use with Page Builder Framework?

Lite uses the theme's accent color for the form fields.

### Do I need to turn on the Page Builder Framework compatibility code?

No. It loads automatically when Page Builder Framework is the parent theme or the child theme.

### Are there right-to-left styles for Page Builder Framework?

Yes. Lite has a right-to-left stylesheet for Page Builder Framework, and PRO has a right-to-left stylesheet for its cart.
