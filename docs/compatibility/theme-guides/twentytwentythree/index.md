---
title: "Twenty Twenty-Three Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Twenty Twenty-Three. See how Lite adapts the checkout order review, and what to check on a staging site first."
sidebar_label: "Twenty Twenty-Three"
slug: /themes/twentytwentythree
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
        "name": "Is compatibility with the Twenty Twenty-Three theme included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Compatibility with Twenty Twenty-Three has been included in Fluid Checkout Lite since Lite 3.1.9. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for Twenty Twenty-Three."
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
        "name": "What does the compatibility code change at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite removes the wrapper that WooCommerce adds around the checkout order review for this theme. This applies to the checkout page and when the checkout updates, only when WooCommerce's support for this theme is available."
        }
      },
      {
        "@type": "Question",
        "name": "Does the checkout follow this theme's dark mode?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout on a staging site before going live."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code for this theme change the cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite removes the wrapper that WooCommerce adds around the checkout order review for this theme only on checkout pages and when the checkout updates, and only when WooCommerce's support for this theme is available. The dedicated compatibility code has no theme-specific stylesheet."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Twenty Twenty-Three Theme for WooCommerce

Fluid Checkout has compatibility code for the Twenty Twenty-Three theme by The WordPress Team, available since Lite 3.1.9. Fluid Checkout adapts the order review markup at checkout for Twenty Twenty-Three. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for Twenty Twenty-Three.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Order review (Lite): on the checkout page and when the checkout updates, Lite removes the wrapper that WooCommerce adds around the checkout order review for this theme. Lite removes this wrapper only when WooCommerce's support for this theme is available.

Styles (Lite): the compatibility code for this theme has no theme-specific stylesheet.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). For other default WordPress themes, see [Twenty Twenty-Four compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfour/) and [Twenty Twenty-Five compatibility](https://docs.fluidcheckout.com/compatibility/themes/twentytwentyfive/).

![Checkout order review with the theme active.](./img/checkout-order-review.webp)

![Checkout order review on mobile with the theme active.](./img/checkout-order-review-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout order review | Yes | Same, PRO includes all Lite features |
| Additional compatibility code | Not applicable | PRO has no dedicated compatibility code for this theme |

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

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above. With PRO, this setting also affects the order received page and the order pay page.

Before going live: on a staging site, check the order review and the checkout buttons on desktop and mobile, including after the checkout updates.

## Known issues

- Checkout buttons: in version 5.1.1, the checkout buttons, including the "Continue" button at the bottom of the order summary on phones, do not use the theme's button styles. Check the checkout buttons on desktop and mobile on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Twenty Twenty-Three theme included in Fluid Checkout Lite or PRO?

Compatibility with Twenty Twenty-Three has been included in Fluid Checkout Lite since Lite 3.1.9. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for Twenty Twenty-Three.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### What does the compatibility code change at checkout?

Lite removes the wrapper that WooCommerce adds around the checkout order review for this theme. This applies to the checkout page and when the checkout updates, only when WooCommerce's support for this theme is available.

### Does the checkout follow this theme's dark mode?

The dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout on a staging site before going live.

### Does the compatibility code for this theme change the cart page?

Lite removes the wrapper that WooCommerce adds around the checkout order review for this theme only on checkout pages and when the checkout updates, and only when WooCommerce's support for this theme is available. The dedicated compatibility code has no theme-specific stylesheet.
