---
title: "Twenty Twenty-Two Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Twenty Twenty-Two theme. See how Lite adapts checkout fields and buttons, and what PRO adds to other pages."
sidebar_label: "Twenty Twenty-Two"
slug: /themes/twentytwentytwo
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
        "name": "What does the compatibility code do for Twenty Twenty-Two?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite applies the theme's button styles to checkout buttons and adjusts the checkout layout, form fields and order summary. PRO adds button styles and layout changes for the cart, side cart and order pay pages. The PRO side cart is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Is Twenty Twenty-Two compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code. Fluid Checkout PRO includes the Lite compatibility code and adds its own."
        }
      },
      {
        "@type": "Question",
        "name": "Which checkout buttons use the Twenty Twenty-Two button styles?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite applies the theme's button styles to the buttons for continuing through checkout, saving changes and applying a coupon. In version 5.1.1, the order summary \"Continue\" button doesn't use the theme's button styles."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO change the side cart with Twenty Twenty-Two?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when the PRO side cart is enabled. PRO applies the theme's button styles to product add-to-cart buttons in the PRO side cart. The PRO side cart is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Twenty Twenty-Two compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Twenty Twenty-Two is the parent theme or the child theme."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the Twenty Twenty-Two compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filters fc_enable_compat_theme_twentytwentytwo and fc_pro_enable_compat_theme_twentytwentytwo control the Lite and PRO compatibility code. Both are enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Twenty Twenty-Two Theme for WooCommerce

Fluid Checkout has compatibility code for the Twenty Twenty-Two theme by The WordPress Team. Fluid Checkout applies the theme's button styles to checkout buttons and adjusts form fields. Fluid Checkout PRO adds its own compatibility code.

We recommend that you check the checkout fields and buttons on desktop and mobile on a staging site before going live. With PRO, also check the cart page, the side cart if you enable it, and the order pay page. The PRO side cart is off by default.

## Compatibility with Twenty Twenty-Two

The compatibility code loads automatically when Twenty Twenty-Two is the parent theme or the child theme.

- Checkout layout: Lite does not add its own container class to the checkout content.
- Order review: on the checkout page and during checkout updates, Lite removes the WooCommerce integration wrappers around the order review when the theme's WooCommerce integration is present.
- Form fields: Lite adjusts the height, left padding, borders and text color of form fields.
- Checkout buttons: Lite applies the theme's button styles to the buttons for continuing through checkout, saving changes and applying a coupon.
- Payment and shipping choices: Lite adjusts the spacing of the shipping and payment radio buttons.
- Order summary amounts: Lite sets the subtotal and product prices in the order summary to normal font weight.
- PRO cart and side cart: when each feature is enabled, PRO applies the theme's button styles to product add-to-cart buttons on the PRO cart page and in the PRO side cart. The PRO side cart is off by default.
- PRO cart and order pay styles: PRO reuses the shipping radio button styles on the cart. On the order pay page, PRO reuses the payment radio button and order summary styles and adjusts the page layout.

Compatibility guides are also available for other default WordPress themes:

- [Twenty Twenty-One compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyone/)
- [Twenty Twenty-Three compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentythree/)
- [Twenty Twenty-Four compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfour/)
- [Twenty Twenty-Five compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfive/)

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with Twenty Twenty-Two, showing the order summary and shipping and payment methods.](./img/twentytwentytwo-checkout.webp)

![PRO order pay page with Twenty Twenty-Two.](./img/twentytwentytwo-pro-order-pay.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Twenty Twenty-Two | Yes | Included from Lite; additional PRO code |
| Checkout layout, fields and buttons | Yes | Included from Lite |
| Add-to-cart buttons on the PRO cart page and side cart | No dedicated compatibility code | Uses the theme's button styles when the feature is enabled; the PRO side cart is off by default |
| PRO cart and order pay styles | No dedicated compatibility code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Twenty Twenty-Two is the parent theme or the child theme.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.
- PRO "Cart" > "Side cart" > "Enable the side cart drawer": the PRO side cart is off by default.

## Known issues

- Order summary "Continue" button: in version 5.1.1, the order summary "Continue" button doesn't use the theme's button styles. Check this button on a staging site before going live.
- Theme folder: the compatibility code loads only when the parent theme or child theme folder keeps its original name, `twentytwentytwo`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Twenty Twenty-Two?

Lite applies the theme's button styles to checkout buttons and adjusts the checkout layout, form fields and order summary. PRO adds button styles and layout changes for the cart, side cart and order pay pages. The PRO side cart is off by default.

### Is Twenty Twenty-Two compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code. Fluid Checkout PRO includes the Lite compatibility code and adds its own.

### Which checkout buttons use the Twenty Twenty-Two button styles?

Lite applies the theme's button styles to the buttons for continuing through checkout, saving changes and applying a coupon. In version 5.1.1, the order summary "Continue" button doesn't use the theme's button styles.

### Does PRO change the side cart with Twenty Twenty-Two?

Yes, when the PRO side cart is enabled. PRO applies the theme's button styles to product add-to-cart buttons in the PRO side cart. The PRO side cart is off by default.

### Do I need to turn on the Twenty Twenty-Two compatibility code?

No. It loads automatically when Twenty Twenty-Two is the parent theme or the child theme.

### Can a developer turn off the Twenty Twenty-Two compatibility code?

Yes. The developer filters fc_enable_compat_theme_twentytwentytwo and fc_pro_enable_compat_theme_twentytwentytwo control the Lite and PRO compatibility code. Both are enabled by default.
