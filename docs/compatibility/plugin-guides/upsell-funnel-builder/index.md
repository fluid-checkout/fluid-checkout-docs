---
title: "Upsell Funnel Builder for WooCommerce and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Upsell Funnel Builder for WooCommerce. See how Lite and PRO place order bumps at checkout and adjust their spacing."
sidebar_label: "Upsell Funnel Builder"
slug: /plugins/upsell-funnel-builder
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
        "name": "Is compatibility with Upsell Funnel Builder for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Upsell Funnel Builder for WooCommerce since Lite 4.1.4. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for this plugin."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the order bump appear by default?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "By default, the order bump appears in the payment step, after the payment gateways. This corresponds to the upsell plugin's default bump location, \"After Payment Gateways\"."
        }
      },
      {
        "@type": "Question",
        "name": "How do I change where the order bump appears?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Change the bump location setting in the upsell plugin. Lite places the order bump according to the location you choose."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Upsell Funnel Builder for WooCommerce

Fluid Checkout has compatibility code for Upsell Funnel Builder for WooCommerce by WP Swings, available since Lite 4.1.4. It places the order bump at checkout according to the location chosen in the plugin and adjusts its spacing. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `upsell-order-bump-offer-for-woocommerce`.

Order bump position (Lite): Lite moves the order bump from the location chosen in the upsell plugin to the matching location in the checkout:

| Bump location | Position at checkout |
|---|---|
| "Before Order Summary" | Before the order review |
| "Before Payment Gateways" | In the payment step, before the payment gateways |
| "After Payment Gateways" (default) | In the payment step, after the payment gateways |
| "Before Place order button" | Before the place order button |

The upsell plugin's default bump location is "After Payment Gateways". Lite uses the same location when the bump location is empty or is not one of the locations above.

![Checkout with the order bump in the payment step.](./img/upsell-funnel-builder-checkout-order-bump-payment.webp)

Order bump spacing (Lite): Lite adjusts the padding and margins of the order bump in the order review and in the payment step.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 4.1.4 | Same, PRO includes all Lite features and has no dedicated code |
| Order bump position | Places the order bump according to the bump location | Same, PRO includes all Lite features |
| Order bump spacing | Adjusts padding and margins in the order review and payment step | Same, PRO includes all Lite features |

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

Change the position of the order bump with the bump location setting in the upsell plugin. Its default is "After Payment Gateways".

![Setting for the order bump location in the upsell plugin.](./img/upsell-funnel-builder-bump-location-setting.webp)

Before going live: on a staging site, check the position and spacing of the order bump at checkout with the bump location your site uses.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Upsell Funnel Builder for WooCommerce included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Upsell Funnel Builder for WooCommerce since Lite 4.1.4. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for this plugin.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder.

### Where does the order bump appear by default?

By default, the order bump appears in the payment step, after the payment gateways. This corresponds to the upsell plugin's default bump location, "After Payment Gateways".

### How do I change where the order bump appears?

Change the bump location setting in the upsell plugin. Lite places the order bump according to the location you choose.
