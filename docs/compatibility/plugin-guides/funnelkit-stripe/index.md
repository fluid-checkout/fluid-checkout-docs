---
title: "FunnelKit Stripe Payment Gateway and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for FunnelKit Stripe Payment Gateway. See how PRO moves the express payment buttons at checkout."
sidebar_label: "FunnelKit Stripe Payment Gateway"
slug: /plugins/funnelkit-stripe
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
        "name": "What does the compatibility code do for FunnelKit Stripe Payment Gateway?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, it moves FunnelKit Stripe's express payment buttons to the express checkout area and removes FunnelKit's separator. PRO also recognizes FunnelKit Stripe's express order requests as express checkout orders."
        }
      },
      {
        "@type": "Question",
        "name": "Is FunnelKit Stripe Payment Gateway compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.2.3. Fluid Checkout Lite has no compatibility code for FunnelKit Stripe Payment Gateway."
        }
      },
      {
        "@type": "Question",
        "name": "Is the express checkout section on by default?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. \"Enable the express checkout section\" in WP Admin > Fluid Checkout > Settings > \"Express checkout\" > \"Express checkout\" is off by default. FunnelKit's \"Enable Express Checkout\" is also off by default. Both need to be enabled, along with the FunnelKit Stripe payment gateway."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO move FunnelKit Stripe buttons on product pages or in the cart?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO moves only the checkout buttons. It does not change FunnelKit's buttons on product pages or in the cart."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the FunnelKit Stripe Payment Gateway compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when FunnelKit Stripe Payment Gateway is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the FunnelKit Stripe compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_funnelkit-stripe-woo-payment-gateway controls the PRO compatibility code. The filter fc_enable_compat_plugin_style_funnelkit-stripe-woo-payment-gateway controls its stylesheet. Both are enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with FunnelKit Stripe Payment Gateway

Fluid Checkout PRO has compatibility code for FunnelKit Stripe Payment Gateway, available since PRO 2.2.3. When the express checkout section is enabled, Fluid Checkout PRO shows FunnelKit Stripe's express payment buttons in that section. The express checkout section is off by default. Fluid Checkout Lite has no compatibility code for FunnelKit Stripe Payment Gateway.

We recommend that you place a test order on a staging site before going live. Check the express payment buttons and complete an express payment and a regular card payment, then check both orders and payments.

## Compatibility with FunnelKit Stripe Payment Gateway

This compatibility code requires PRO. It loads automatically when FunnelKit Stripe Payment Gateway is active.

- Express payment buttons: PRO moves FunnelKit Stripe's express payment buttons from their configured checkout position to the express checkout area.
- Separator: PRO removes FunnelKit's separator from the button output.
- Order processing: PRO recognizes FunnelKit Stripe's express order requests as express checkout orders.
- Styling: PRO removes the margin and padding around the FunnelKit buttons and limits them to the available width.

Payment Plugins for Stripe WooCommerce is a separate plugin with its own guide: [Payment Plugins for Stripe WooCommerce compatibility](https://docs.fluidcheckout.com/compatibility/plugins/payment-plugins-stripe/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![FunnelKit Stripe Express Checkout settings.](./img/funnelkit-stripe-settings.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for FunnelKit Stripe Payment Gateway | No dedicated code | Yes, since 2.2.3 |
| FunnelKit Stripe express payment buttons | No dedicated code | Moved to the express checkout area when enabled |

## Recommended settings

No setting turns this compatibility code on or off as a whole. It loads automatically when FunnelKit Stripe Payment Gateway is active and PRO is installed.

The express payment buttons move only when all of these settings are enabled:

- In WP Admin > Fluid Checkout > Settings, open "Express checkout" > "Express checkout" and turn on "Enable the express checkout section". It is off by default.
- Enable the FunnelKit Stripe payment gateway.
- In FunnelKit Stripe settings > "Express Checkout", turn on "Enable Express Checkout". It is off by default.

FunnelKit Stripe settings > "Express Checkout" > "Checkout page options" > "Button position" has the options "Above checkout form" (default) and "Above billing details". PRO uses this position to find the original button and remove it.

## Known issues

- Lite: Lite has no compatibility code for FunnelKit Stripe Payment Gateway.
- Express payment buttons not moved: PRO does not move the buttons if either the PRO express checkout section or FunnelKit's express checkout setting is off. Both are off by default. After changing these settings, check the checkout on a staging site before going live.
- Product and cart pages: PRO moves only the checkout buttons. It does not change FunnelKit's buttons on product pages or in the cart.
- Other Stripe plugins: this compatibility code is for FunnelKit Stripe Payment Gateway. It is a different plugin from Payment Plugins for Stripe WooCommerce and WooCommerce Stripe Gateway.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `funnelkit-stripe-woo-payment-gateway`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for FunnelKit Stripe Payment Gateway?

With PRO, it moves FunnelKit Stripe's express payment buttons to the express checkout area and removes FunnelKit's separator. PRO also recognizes FunnelKit Stripe's express order requests as express checkout orders.

### Is FunnelKit Stripe Payment Gateway compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.2.3. Fluid Checkout Lite has no compatibility code for FunnelKit Stripe Payment Gateway.

### Is the express checkout section on by default?

No. "Enable the express checkout section" in WP Admin > Fluid Checkout > Settings > "Express checkout" > "Express checkout" is off by default. FunnelKit's "Enable Express Checkout" is also off by default. Both need to be enabled, along with the FunnelKit Stripe payment gateway.

### Does PRO move FunnelKit Stripe buttons on product pages or in the cart?

No. PRO moves only the checkout buttons. It does not change FunnelKit's buttons on product pages or in the cart.

### Do I need to turn on the FunnelKit Stripe Payment Gateway compatibility code?

No. It loads automatically when FunnelKit Stripe Payment Gateway is active and PRO is installed.

### Can a developer turn off the FunnelKit Stripe compatibility code?

Yes. The developer filter fc_pro_enable_compat_plugin_funnelkit-stripe-woo-payment-gateway controls the PRO compatibility code. The filter fc_enable_compat_plugin_style_funnelkit-stripe-woo-payment-gateway controls its stylesheet. Both are enabled by default.
