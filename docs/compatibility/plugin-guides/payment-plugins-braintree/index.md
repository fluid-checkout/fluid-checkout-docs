---
title: "Payment Plugins Braintree and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Payment Plugins Braintree For WooCommerce. See how PRO moves the express payment buttons into express checkout."
sidebar_label: "Payment Plugins Braintree"
slug: /plugins/payment-plugins-braintree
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
        "name": "Is compatibility with Payment Plugins Braintree For WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 1.6.3. Fluid Checkout Lite has no compatibility code for Payment Plugins Braintree For WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when Payment Plugins Braintree For WooCommerce is active in its original folder. It requires PRO."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show the express payment buttons?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on \"Enable the express checkout section\" under \"Express checkout\" in WP Admin > Fluid Checkout > Settings. This setting is off by default. Braintree also shows its banner only for gateways for which its checkout banner is enabled."
        }
      },
      {
        "@type": "Question",
        "name": "Where do the express payment buttons appear?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO moves them into the express checkout section."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Payment Plugins Braintree For WooCommerce

Fluid Checkout PRO has compatibility code for Payment Plugins Braintree For WooCommerce by Payment Plugins, available since PRO 1.6.3. It moves the Braintree express payment buttons into the express checkout section. The express checkout section must be enabled with "Enable the express checkout section", which is off by default. Fluid Checkout Lite has no compatibility code for Payment Plugins Braintree For WooCommerce.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with Payment Plugins Braintree For WooCommerce

This compatibility code requires PRO. The compatibility code loads automatically when Payment Plugins Braintree For WooCommerce is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `woo-payment-gateway`.

The express checkout section appears only when "Enable the express checkout section", under "Express checkout" in WP Admin > Fluid Checkout > Settings, is on. This setting is off by default.

Express checkout buttons (PRO): PRO moves Braintree's checkout banner, which contains the express payment buttons, from before the customer details to the express checkout section.

Express button display (PRO): PRO uses a copy of Braintree's banner template that removes whitespace inside the gateway list items. PRO also styles the banner and its buttons inside the express checkout section.

Braintree shows the banner only for gateways for which its checkout banner is enabled.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | No dedicated code | Yes, since 1.6.3 |
| Express checkout buttons | No dedicated code | Moves the Braintree express payment buttons into the express checkout section |
| Banner template | No dedicated code | Removes whitespace inside the gateway list items |
| Express checkout styles | No dedicated code | Styles the banner and its buttons inside the express checkout section |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

This PRO setting is in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Express checkout" | "Enable the express checkout section" | Off |

Braintree shows the banner only for gateways for which its checkout banner is enabled.

Before going live, check the following on a staging site with PRO:

- Turn on "Enable the express checkout section" in "Express checkout".
- In Braintree Gateway > Settings, enable your express gateway and add "Express Checkout" to "Sections" for Braintree PayPal Gateway, or to "Pages Enabled On" for Braintree Apple Pay Gateway and Braintree Google Pay Gateway.
- Check the Braintree express payment buttons in the express checkout section.
- Set "Active Environment" to "Sandbox" under Braintree Gateway > Settings > "API Settings", and enter your sandbox API keys. On the staging site, complete an express payment and a regular card payment with "Braintree CC Gateway", and check both orders.
- Before handover, switch the live site to the client's live Braintree settings.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Payment Plugins Braintree For WooCommerce included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 1.6.3. Fluid Checkout Lite has no compatibility code for Payment Plugins Braintree For WooCommerce.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when Payment Plugins Braintree For WooCommerce is active in its original folder. It requires PRO.

### How do I show the express payment buttons?

Turn on "Enable the express checkout section" under "Express checkout" in WP Admin > Fluid Checkout > Settings. This setting is off by default. Braintree also shows its banner only for gateways for which its checkout banner is enabled.

### Where do the express payment buttons appear?

PRO moves them into the express checkout section.
