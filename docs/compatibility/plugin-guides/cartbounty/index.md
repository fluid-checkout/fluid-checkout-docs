---
title: "CartBounty Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for CartBounty and CartBounty Pro. See how saved customer details are restored to the checkout."
sidebar_label: "CartBounty"
slug: /plugins/cartbounty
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
        "name": "What does the compatibility code do for CartBounty?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It restores customer details saved by CartBounty into the checkout session. This happens when CartBounty returns a saved cart on the checkout page or during a checkout update."
        }
      },
      {
        "@type": "Question",
        "name": "Is CartBounty compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Fluid Checkout Lite includes the compatibility code since 4.0.0. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for CartBounty."
        }
      },
      {
        "@type": "Question",
        "name": "Which saved details are restored?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The saved name, surname, email, phone, country, city and postcode are restored to the billing fields. Other fields saved by CartBounty are also restored, and they replace mapped fields if both have the same field."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code cover CartBounty Pro?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite includes the compatibility code for both CartBounty and CartBounty Pro."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need a recovery link to restore a saved cart?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite does not check for a recovery link. It restores the saved details whenever CartBounty returns a saved cart on the checkout page or during a checkout update."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the CartBounty compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when CartBounty or CartBounty Pro is active."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the CartBounty compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filters are fc_enable_compat_plugin_woo-save-abandoned-carts for CartBounty and fc_enable_compat_plugin_woo-save-abandoned-carts-pro for CartBounty Pro. Both are enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with CartBounty

Fluid Checkout has compatibility code for CartBounty by Streamline.lv and for CartBounty Pro, available since Lite 4.0.0. Fluid Checkout restores customer details saved by CartBounty into the checkout session. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for CartBounty or CartBounty Pro.

We recommend that you check a saved cart on a staging site before going live. Enter customer details with a test email address, leave the checkout without ordering, and return to the saved cart to check the restored details.

## Compatibility with CartBounty

The compatibility code loads automatically when CartBounty or CartBounty Pro is active.

- Restoring saved details: when CartBounty returns a saved cart on the checkout page or during a checkout update, Lite writes the saved values to its checkout session.
- Saved customer details: Lite maps these saved customer details to the billing fields:
  - Name and surname
  - Email and phone
  - Country, city and postcode
- Other saved fields: Lite then adds the other fields saved by CartBounty. These replace mapped fields if both have the same field.
- CartBounty Pro: Lite uses the same compatibility code for CartBounty Pro. This does not require PRO.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout after returning to a cart saved by CartBounty, with the saved customer details filled in.](./img/saved-cart-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for CartBounty and CartBounty Pro | Yes, since 4.0.0 | Included from Lite; no dedicated code |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when CartBounty or CartBounty Pro is active.

## Known issues

- Restored fields: in version 5.1.1, Lite copies any non-null field from the saved cart into the checkout session without excluding server-only session fields. Check the restored checkout data on a staging site before going live.
- Restoring outside checkout: Lite takes over the restoration from CartBounty, but restores saved details only on the checkout page or during a checkout update.
- Account creation and shipping: the compatibility code has no separate handling for creating an account or shipping to a different address, which CartBounty Pro handles separately. Check these options on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woo-save-abandoned-carts` for CartBounty or `woo-save-abandoned-carts-pro` for CartBounty Pro.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for CartBounty?

It restores customer details saved by CartBounty into the checkout session. This happens when CartBounty returns a saved cart on the checkout page or during a checkout update.

### Is CartBounty compatibility included in Fluid Checkout Lite or PRO?

Fluid Checkout Lite includes the compatibility code since 4.0.0. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for CartBounty.

### Which saved details are restored?

The saved name, surname, email, phone, country, city and postcode are restored to the billing fields. Other fields saved by CartBounty are also restored, and they replace mapped fields if both have the same field.

### Does the compatibility code cover CartBounty Pro?

Yes. Lite includes the compatibility code for both CartBounty and CartBounty Pro.

### Do I need a recovery link to restore a saved cart?

Lite does not check for a recovery link. It restores the saved details whenever CartBounty returns a saved cart on the checkout page or during a checkout update.

### Do I need to turn on the CartBounty compatibility code?

No. It loads automatically when CartBounty or CartBounty Pro is active.

### Can a developer turn off the CartBounty compatibility code?

Yes. The developer filters are fc_enable_compat_plugin_woo-save-abandoned-carts for CartBounty and fc_enable_compat_plugin_woo-save-abandoned-carts-pro for CartBounty Pro. Both are enabled by default.
