---
title: "Minimog Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Minimog. See how Lite adapts the checkout layout and fields, and what PRO adds for the cart and order details."
sidebar_label: "Minimog"
slug: /themes/minimog
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Minimog theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Minimog since Lite 2.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Minimog since PRO 1.4.5."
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
      "name": "Does the checkout use the theme's secondary color?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite uses the theme's secondary color as the field accent."
      }
    },
    {
      "@type": "Question",
      "name": "What happens to the theme's quantity buttons?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO removes the theme's plus and minus quantity buttons on the optimized cart page, and at checkout when the PRO edit cart feature is on."
      }
    },
    {
      "@type": "Question",
      "name": "Are there dedicated changes for sticky checkout elements or the side cart with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no dedicated side cart or sticky header compatibility changes for this theme. The PRO side cart is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Minimog Theme for WooCommerce

Fluid Checkout has compatibility code for the Minimog theme, available since Lite 2.1.0. Fluid Checkout adapts the checkout layout and fields to Minimog and uses the theme's secondary color as the accent. Fluid Checkout PRO adds matching changes for the cart page, the checkout edit cart section and order details.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- Lite stops adding its own container class.
- When the checkout uses the theme's header and footer, Lite adds the theme's wide container class.

Form fields (Lite):

- Lite sets the checkout field height, left padding and corners.
- Lite uses the theme's secondary color as the field accent.

Payment section and order summary (Lite): Lite removes the theme's payment title after the order review, removes the spacing between payment methods, and adjusts padding in the order summary.

Checkout scripts (Lite): at checkout, Lite replaces WooCommerce's checkout related scripts with Fluid Checkout's versions.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, fields, payment section and scripts | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Uses the same wide container class when the cart page feature is on and the cart uses the theme's header and footer. Unloads the theme's cart script |
| Quantity buttons | No dedicated changes | Removes the theme's plus and minus quantity buttons on the optimized cart page, and at checkout when the PRO edit cart feature is on |
| Cart styles | No dedicated cart styles | Adjusts spacing below the theme's cart goal section and padding in the cart order summary |
| Order details | No dedicated order styles | Removes the shadow around order details |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. No dedicated side cart compatibility |

## Cart page, edit cart and order details in PRO

When "Enable cart page optimizations" is on and the cart uses the theme's header and footer, PRO adds the same wide container class as the checkout. On the optimized cart page, PRO unloads the theme's cart script and uses Fluid Checkout's script replacement.

PRO removes the theme's plus and minus quantity buttons on the optimized cart page, and at checkout when the PRO edit cart feature is on. If the cart page feature is on, PRO also unloads the theme's quantity button script.

PRO adjusts spacing below the theme's cart goal section and padding in the cart order summary. On order details, PRO removes the shadow around order details.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/). For the edit cart feature, see [Checkout edit cart](https://fluidcheckout.com/docs/feature-checkout-edit-cart/).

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

The theme container class is added only when the checkout or cart uses the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

## Known issues

- Quantity buttons: on the optimized cart page, and at checkout when the PRO edit cart feature is on, the theme's own quantity buttons are removed. Check the quantity controls on a staging site before going live.
- Side cart: the PRO side cart is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Minimog theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Minimog since Lite 2.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Minimog since PRO 1.4.5.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout use the theme's secondary color?

Yes. Lite uses the theme's secondary color as the field accent.

### What happens to the theme's quantity buttons?

PRO removes the theme's plus and minus quantity buttons on the optimized cart page, and at checkout when the PRO edit cart feature is on.

### Are there dedicated changes for sticky checkout elements or the side cart with this theme?

No. There are no dedicated side cart or sticky header compatibility changes for this theme. The PRO side cart is off by default.
