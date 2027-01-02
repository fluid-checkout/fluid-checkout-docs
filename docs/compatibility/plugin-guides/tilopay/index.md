---
title: "Tilopay Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Tilopay. See how Lite and PRO show the Tilopay logo and card logos, and give the payment method an accessible name."
sidebar_label: "Tilopay"
slug: /plugins/tilopay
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
        "name": "Is compatibility with Tilopay included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Tilopay since Lite 3.0.2. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for Tilopay."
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
        "name": "Does this compatibility code change a custom payment method title?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite adds an accessible name only when the Tilopay \"Title\" setting is empty or set to \"Pay with\". Other titles, including custom titles and the current Tilopay default \"Tilopay\", are left unchanged."
        }
      },
      {
        "@type": "Question",
        "name": "Which card and payment logos appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The card and payment logos selected in Tilopay's logo options appear alongside Tilopay's own logo."
        }
      },
      {
        "@type": "Question",
        "name": "Can I use Tilopay together with Payment Plugins for PayPal WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "In version 5.1.1, activating both plugins causes a fatal error in Lite and PRO. Each of these two payment plugins works when the other is not active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Tilopay

Fluid Checkout has compatibility code for Tilopay, available since Lite 3.0.2. It shows Tilopay's logo and the selected card and payment logos for the payment method, and gives the payment method an accessible name when its title is empty or is "Pay with". Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `tilopay`.

Payment method title (Lite): when the Tilopay "Title" setting is empty or set to "Pay with", Lite changes the payment method title to "Pay with" and adds "Tilopay" as text that only screen readers receive, so the payment method has an accessible name. Other titles, including the current Tilopay default "Tilopay", are left unchanged.

Payment method logos (Lite): Lite replaces the payment method icon with Tilopay's logo. It also adds the card and payment logos selected in Tilopay's logo options:

- Visa
- Mastercard
- American Express
- Sinpe Móvil
- Credix
- Sistema Clave
- Tasa Cero
- Mini Cuotas

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 3.0.2 | Same, PRO includes all Lite features and has no dedicated code |
| Payment method title | Adds an accessible name when the title is empty or is "Pay with" | Same, PRO includes all Lite features |
| Payment method logos | Shows Tilopay's logo and the selected card and payment logos | Same, PRO includes all Lite features |

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

Tilopay's logo options determine which additional card and payment logos appear.

Before going live: on a staging site, check the payment method title and logos at checkout. Turn on Test mode in the Tilopay dashboard for a separate testing account, place a test order with a test card, and check the resulting order and payment. Tilopay has no test mode setting in WordPress. Test mode applies to the Tilopay account itself, so do not turn it on for an account that takes live payments.

## Known issues

- Fatal error with Payment Plugins for PayPal WooCommerce: in version 5.1.1, a fatal error occurs when Tilopay and Payment Plugins for PayPal WooCommerce are both active, in both Lite and PRO. Each of these two payment plugins works when the other is not active. Before going live, check on a staging site that the home page and checkout load with the payment plugins your site uses.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Tilopay included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Tilopay since Lite 3.0.2. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for Tilopay.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder.

### Does this compatibility code change a custom payment method title?

No. Lite adds an accessible name only when the Tilopay "Title" setting is empty or set to "Pay with". Other titles, including custom titles and the current Tilopay default "Tilopay", are left unchanged.

### Which card and payment logos appear at checkout?

The card and payment logos selected in Tilopay's logo options appear alongside Tilopay's own logo.

### Can I use Tilopay together with Payment Plugins for PayPal WooCommerce?

In version 5.1.1, activating both plugins causes a fatal error in Lite and PRO. Each of these two payment plugins works when the other is not active.
