---
title: "SUMO Subscriptions Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for SUMO Subscriptions by Fantastic Plugins. See how checkout shows subscription plans and how customers change payments."
sidebar_label: "SUMO Subscriptions"
slug: /plugins/sumo-subscriptions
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
        "name": "What does the compatibility code do for SUMO Subscriptions?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "At checkout, Lite removes the WooCommerce price text so that the subscription plan text from SUMO Subscriptions appears without showing the price twice. PRO uses the standard order payment page when customers add or change a subscription payment method."
        }
      },
      {
        "@type": "Question",
        "name": "Is SUMO Subscriptions compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.1.4. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.1.4."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code change the cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite changes only the displayed price text at checkout. The cart page is unchanged."
        }
      },
      {
        "@type": "Question",
        "name": "Which page do customers use to change a SUMO subscription payment method with PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "They use the standard order payment page. Other order pay pages keep the PRO layout."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the SUMO Subscriptions compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when SUMO Subscriptions is active."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_sumosubscriptions controls the Lite compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with SUMO Subscriptions

Fluid Checkout has compatibility code for SUMO Subscriptions by Fantastic Plugins, available since Lite 4.1.4. At checkout, Fluid Checkout shows the subscription plan text from SUMO Subscriptions for subscription products. Fluid Checkout PRO adds its own compatibility code since PRO 3.1.4.

We recommend that you check a subscription product on the cart and at checkout on a staging site before going live, and place a test subscription order. With PRO, also add or change the payment method of a test subscription as the customer.

## Compatibility with SUMO Subscriptions

The compatibility code loads automatically when SUMO Subscriptions is active.

- Subscription products at checkout: Lite removes the WooCommerce price text before SUMO Subscriptions adds its own subscription plan text, so the price is not shown twice.
- Display only: this change affects only the displayed price text.
- Cart page: Lite leaves the prices of cart items unchanged.
- PRO subscription payment method: when a customer adds or changes the payment method of a SUMO subscription, PRO uses the standard order payment page instead of the PRO order pay page.

These are separate plugins with their own guides:

- [WooCommerce Subscriptions compatibility](https://docs.fluidcheckout.com/compatibility/plugins/woocommerce-subscriptions/)
- [Woo All Products For Subscriptions compatibility](https://docs.fluidcheckout.com/compatibility/plugins/all-products-for-subscriptions/)

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with a SUMO Subscriptions product showing its subscription plan text.](./img/sumo-subscriptions-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for SUMO Subscriptions | Yes, since 4.1.4 | Included from Lite; additional PRO code since 3.1.4 |
| Subscription plan text at checkout | Yes | Included from Lite |
| Standard order payment page for adding or changing a subscription payment method | No dedicated compatibility code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when SUMO Subscriptions is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Order pay" > "Enable order pay page optimizations": on by default.

## Known issues

- Cart page: the compatibility code changes subscription product displays only at checkout. The cart page is unchanged.
- Other order payment pages: PRO changes the order payment page only when a customer adds or changes the payment method of a SUMO subscription. Other order pay pages keep the PRO layout.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `sumosubscriptions`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for SUMO Subscriptions?

At checkout, Lite removes the WooCommerce price text so that the subscription plan text from SUMO Subscriptions appears without showing the price twice. PRO uses the standard order payment page when customers add or change a subscription payment method.

### Is SUMO Subscriptions compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.1.4. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.1.4.

### Does the compatibility code change the cart page?

No. Lite changes only the displayed price text at checkout. The cart page is unchanged.

### Which page do customers use to change a SUMO subscription payment method with PRO?

They use the standard order payment page. Other order pay pages keep the PRO layout.

### Do I need to turn on the SUMO Subscriptions compatibility code?

No. It loads automatically when SUMO Subscriptions is active.

### Can a developer turn off the compatibility code for this plugin?

Yes. The developer filter fc_enable_compat_plugin_sumosubscriptions controls the Lite compatibility code and is enabled by default.
