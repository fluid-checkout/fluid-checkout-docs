---
title: "Woo All Products For Subscriptions, Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Woo All Products For Subscriptions. See how customers choose subscription plans on the cart and at checkout."
sidebar_label: "Woo All Products For Subscriptions"
slug: /plugins/all-products-for-subscriptions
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
        "name": "What does the compatibility code do for Woo All Products For Subscriptions?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, it shows the available subscription plans for each product on the cart and, when allowed, a one-time purchase option. It can also show the same choices in the checkout order summary."
        }
      },
      {
        "@type": "Question",
        "name": "Is Woo All Products For Subscriptions compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO. The full compatibility, including subscription plan choices, is available since PRO 2.2.3. PRO 2.2.2 contained only the cart script. Fluid Checkout Lite has no compatibility code for Woo All Products For Subscriptions."
        }
      },
      {
        "@type": "Question",
        "name": "Can customers change subscription plans at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Not by default. Customers can change them at checkout when both \"Enable editing cart items at checkout\" and \"Subscription plans\" are enabled. The first setting is off by default, and \"Subscription plans\" is on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Why are no subscription plan choices shown for a product?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO shows no choice when a product requires a subscription and has only one subscription plan, or when the product does not support subscription plan options in the cart. The subscription plan choices are also not shown in the mini cart."
        }
      },
      {
        "@type": "Question",
        "name": "Can customers choose a one-time purchase?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO shows a one-time purchase option with the subscription plans when that option is allowed for the product."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Woo All Products For Subscriptions compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Woo All Products For Subscriptions is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Does turning off \"Subscription plans\" remove the choices from the cart?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The \"Subscription plans\" setting controls only the checkout."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Woo All Products For Subscriptions

Fluid Checkout PRO has compatibility code for Woo All Products For Subscriptions by WooCommerce, with the full compatibility available since PRO 2.2.3. Fluid Checkout PRO shows subscription plan choices on the cart and can also show them in the checkout order summary. Fluid Checkout Lite has no compatibility code for Woo All Products For Subscriptions.

We recommend that you check the subscription plan choices on a staging site before going live. Switch between subscription plans and a one-time purchase on the cart, and at checkout if checkout editing is enabled. Place a test order with a payment gateway in test mode and check the subscription.

## Compatibility with Woo All Products For Subscriptions

This compatibility code requires PRO. It loads automatically when Woo All Products For Subscriptions is active.

- Subscription plans on the cart: PRO replaces the plugin's display of subscription plan choices on the cart with its own display, based on the plugin's template. Customers see the available subscription plans and, when allowed, a one-time purchase option.
- Subscription plans at checkout: PRO shows the same subscription plan choices for each product in the checkout order summary when both "Enable editing cart items at checkout" and "Subscription plans" are enabled. Customers cannot change subscription plans at checkout by default, because editing cart items at checkout is off by default.
- One-time purchase option: PRO resets the value of one-time purchase radio buttons after the cart items refresh and after the checkout updates.

The [WooCommerce Subscriptions compatibility guide](https://docs.fluidcheckout.com/compatibility/plugins/woocommerce-subscriptions/) covers the separate WooCommerce Subscriptions plugin.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO cart with a product offering subscription plans and a one-time purchase.](./img/all-products-for-subscriptions-cart.webp)

![PRO checkout order summary with subscription plan choices.](./img/all-products-for-subscriptions-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Full compatibility code for Woo All Products For Subscriptions | No dedicated code | Yes, since 2.2.3 |
| Subscription plans on the cart | No dedicated code | Yes |
| Subscription plans at checkout | No dedicated code | Yes, when enabled |

## Recommended settings

No setting turns this compatibility code on or off as a whole. It loads automatically when Woo All Products For Subscriptions is active and PRO is installed.

To show the subscription plan choices at checkout, enable both of these PRO settings in WP Admin > Fluid Checkout > Settings:
- "Checkout" > "Cart items" > "Enable editing cart items at checkout": off by default.
- "Integrations" > "Woo All Products For Subscriptions" > "Subscription plans": on by default. Its label is "Show the subscription plan change options for each product in the order summary section on the checkout page".

## Known issues

- Lite: Lite has no compatibility code for Woo All Products For Subscriptions.
- Checkout: by default, the subscription plan choices are not shown at checkout, because "Enable editing cart items at checkout" is off by default.
- No plan choices: PRO shows no choice when a product requires a subscription and has only one subscription plan, or when the product does not support subscription plan options in the cart.
- Mini cart: the subscription plan choices are not shown in the mini cart.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-all-products-for-subscriptions`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Woo All Products For Subscriptions?

With PRO, it shows the available subscription plans for each product on the cart and, when allowed, a one-time purchase option. It can also show the same choices in the checkout order summary.

### Is Woo All Products For Subscriptions compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO. The full compatibility, including subscription plan choices, is available since PRO 2.2.3. PRO 2.2.2 contained only the cart script. Fluid Checkout Lite has no compatibility code for Woo All Products For Subscriptions.

### Can customers change subscription plans at checkout?

Not by default. Customers can change them at checkout when both "Enable editing cart items at checkout" and "Subscription plans" are enabled. The first setting is off by default, and "Subscription plans" is on by default.

### Why are no subscription plan choices shown for a product?

PRO shows no choice when a product requires a subscription and has only one subscription plan, or when the product does not support subscription plan options in the cart. The subscription plan choices are also not shown in the mini cart.

### Can customers choose a one-time purchase?

PRO shows a one-time purchase option with the subscription plans when that option is allowed for the product.

### Do I need to turn on the Woo All Products For Subscriptions compatibility code?

No. It loads automatically when Woo All Products For Subscriptions is active and PRO is installed.

### Does turning off "Subscription plans" remove the choices from the cart?

No. The "Subscription plans" setting controls only the checkout.
