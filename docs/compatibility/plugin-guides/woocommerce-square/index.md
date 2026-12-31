---
title: "WooCommerce Square Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Square. See how PRO handles guest orders with Account matching and checkout updates with Address Book."
sidebar_label: "WooCommerce Square"
slug: /plugins/woocommerce-square
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for WooCommerce Square?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and Account matching, it links a guest's order to the existing account after the Square payment is completed. It also prevents a checkout update loop caused by Square and the create account checkbox when Address Book is active."
      }
    },
    {
      "@type": "Question",
      "name": "Is WooCommerce Square compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It requires Fluid Checkout PRO and is available since PRO 5.1.0. Fluid Checkout Lite has no compatibility code for WooCommerce Square."
      }
    },
    {
      "@type": "Question",
      "name": "When does PRO link a guest's order to an existing account with Square?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "For guest checkout with Account matching, PRO waits until the Square payment is complete. This applies when the payment method is Square credit card or Square Cash App Pay and Account matching matches the guest by billing email. The matched customer is linked when the payment is complete, or when the order becomes processing, completed or on hold."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code move Square buttons into the express checkout section?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It does not add express checkout buttons or move Square buttons into the PRO express checkout section."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the WooCommerce Square compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when WooCommerce Square is active and PRO is installed."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on Account matching or Address Book to use the Square compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The compatibility code loads automatically with PRO when WooCommerce Square is active. The guest order handling applies when Account matching is enabled, and the checkout update handling applies when Address Book is active. Both features are off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Square

Fluid Checkout PRO has compatibility code for WooCommerce Square, available since PRO 5.1.0. With Account matching, Fluid Checkout PRO links a guest's order to the existing account after the Square payment is completed. Fluid Checkout PRO also prevents a checkout update loop caused by Square and the create account checkbox when Address Book is active. Fluid Checkout Lite has no compatibility code for WooCommerce Square.

We recommend that you check guest checkout with Square on a staging site before going live.

## Compatibility with WooCommerce Square

This compatibility code requires PRO. It loads automatically when WooCommerce Square is active.

- Guest orders and Account matching: for guest checkout, PRO waits to link a matched customer to the order until the payment is complete, when the payment method is Square credit card or Square Cash App Pay.
- When the customer is linked: the matched customer is linked when the payment is complete, or when the order becomes processing, completed or on hold. This applies when Account matching matches the guest by billing email.
- Checkout updates: at checkout, PRO prevents Square from triggering a change on the "create account" checkbox while Square handles saved payment methods. This prevents the repeated checkout updates that could happen when Address Book is active.

The compatibility code does not add express checkout buttons or move Square buttons into the PRO express checkout section.

For more about these features, see [Account matching](https://fluidcheckout.com/docs/feature-account-matching/) and [Address Book](https://fluidcheckout.com/docs/feature-address-book/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Square | None | Yes, since 5.1.0 |
| Guest orders linked after the Square payment is completed, with Account matching | No dedicated code | Yes |
| Checkout update loop with Square and Address Book prevented | No | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Square is active and PRO is installed.

The guest order handling applies when Account matching is enabled. In WP Admin > Fluid Checkout > Settings, under "Customer accounts" > "Account matching", the checkbox "Enable the account matching feature" is off by default.

The checkout update handling applies when Address Book is active. In WP Admin > Fluid Checkout > Settings, under "Address book", the checkbox "Enable the address book feature" is off by default.

## Known issues

- Lite: Lite has no compatibility code for WooCommerce Square.
- Express checkout: the compatibility code does not move Square buttons into the PRO express checkout section.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `woocommerce-square` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Square?

With PRO and Account matching, it links a guest's order to the existing account after the Square payment is completed. It also prevents a checkout update loop caused by Square and the create account checkbox when Address Book is active.

### Is WooCommerce Square compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 5.1.0. Fluid Checkout Lite has no compatibility code for WooCommerce Square.

### When does PRO link a guest's order to an existing account with Square?

For guest checkout with Account matching, PRO waits until the Square payment is complete. This applies when the payment method is Square credit card or Square Cash App Pay and Account matching matches the guest by billing email. The matched customer is linked when the payment is complete, or when the order becomes processing, completed or on hold.

### Does the compatibility code move Square buttons into the express checkout section?

No. It does not add express checkout buttons or move Square buttons into the PRO express checkout section.

### Do I need to turn on the WooCommerce Square compatibility code?

No. It loads automatically when WooCommerce Square is active and PRO is installed.

### Do I need to turn on Account matching or Address Book to use the Square compatibility code?

The compatibility code loads automatically with PRO when WooCommerce Square is active. The guest order handling applies when Account matching is enabled, and the checkout update handling applies when Address Book is active. Both features are off by default.
