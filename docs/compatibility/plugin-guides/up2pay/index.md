---
title: "Up2pay e-Transactions Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway. See how PRO handles international phone fields with Up2pay."
sidebar_label: "Up2pay"
slug: /plugins/up2pay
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
        "name": "Is Up2pay e-Transactions WooCommerce Payment Gateway compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.2.2. Fluid Checkout Lite has no compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway."
        }
      },
      {
        "@type": "Question",
        "name": "Can I use PRO international phone fields with Up2pay active?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO disables its international phone fields whenever Up2pay is active, even if \"Enable country on phone fields\" is enabled. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO change the saved phone field setting?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO overrides the setting while Up2pay is active but leaves the saved value unchanged."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code change the Up2pay payment gateway?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. There is no dedicated compatibility code that changes the payment gateway itself."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Up2pay e-Transactions WooCommerce Payment Gateway compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Up2pay is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_e-transactions-wc controls the PRO compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Up2pay e-Transactions WooCommerce Payment Gateway

Fluid Checkout PRO has compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway by Verifone e-commerce, available since PRO 2.2.2. When Up2pay is active, PRO turns off its international phone fields. Fluid Checkout Lite has no compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway.

We recommend that you check the phone field at checkout on a staging site before going live, with Up2pay active. Place test orders with Up2pay in sandbox or test mode, and check the saved phone number and payment on each order. Before handover, switch the live site to the client's live Up2pay settings, and tell the client that PRO turns off international phone fields while Up2pay is active.

## Compatibility with Up2pay e-Transactions WooCommerce Payment Gateway

This compatibility code requires PRO. The compatibility code loads automatically when Up2pay is active and PRO is installed. The plugin folder must keep its original name, `e-transactions-wc`.

- International phone fields: PRO always disables its international phone fields when Up2pay is active. This applies even when "Enable country on phone fields" is enabled. That setting is off by default.
- Saved setting: PRO does not rewrite the saved value of "Enable country on phone fields".
- Payment gateway: PRO has no dedicated compatibility code that changes the Up2pay payment gateway itself.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Phone field at checkout with PRO and Up2pay active.](./img/e-transactions-wc-pro-checkout-phone.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway | No dedicated code | Yes, since 2.2.2 |
| International phone fields | No dedicated code | Disables PRO international phone fields when Up2pay is active, even if the setting is enabled; the setting is off by default |
| Payment gateway | No dedicated code | No dedicated code |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Up2pay is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings:

- PRO "Phone fields" > "Phone country code & validation" > "Country" > "Enable country on phone fields": off by default. PRO overrides this setting while Up2pay is active.

## Known issues

- Phone settings screen: in version 5.1.1, the admin screen still shows the saved value of "Enable country on phone fields" and does not explain that PRO overrides it while Up2pay is active.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Up2pay e-Transactions WooCommerce Payment Gateway compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.2.2. Fluid Checkout Lite has no compatibility code for Up2pay e-Transactions WooCommerce Payment Gateway.

### Can I use PRO international phone fields with Up2pay active?

No. PRO disables its international phone fields whenever Up2pay is active, even if "Enable country on phone fields" is enabled. This setting is off by default.

### Does PRO change the saved phone field setting?

No. PRO overrides the setting while Up2pay is active but leaves the saved value unchanged.

### Does the compatibility code change the Up2pay payment gateway?

No. There is no dedicated compatibility code that changes the payment gateway itself.

### Do I need to turn on the Up2pay e-Transactions WooCommerce Payment Gateway compatibility code?

No. It loads automatically when Up2pay is active and PRO is installed.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_pro_enable_compat_plugin_e-transactions-wc controls the PRO compatibility code and is enabled by default.
