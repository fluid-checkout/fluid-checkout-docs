---
title: "Omnisend for WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Omnisend for WooCommerce. See how the Omnisend newsletter checkbox appears after the contact fields at checkout."
sidebar_label: "Omnisend"
slug: /plugins/omnisend
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Omnisend for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It places the Omnisend newsletter checkbox after the contact fields at checkout. The checkbox follows the Omnisend settings for enabling it, its consent text and whether it is preselected."
      }
    },
    {
      "@type": "Question",
      "name": "Is Omnisend for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite since 4.0.4. Fluid Checkout PRO includes all Lite features and adds no Omnisend code of its own."
      }
    },
    {
      "@type": "Question",
      "name": "Where does the Omnisend newsletter checkbox appear at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It appears after the contact fields at checkout, instead of after the billing form."
      }
    },
    {
      "@type": "Question",
      "name": "Does the Omnisend SMS opt-in checkbox appear at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code removes Omnisend's original checkout output, which also includes the optional SMS opt-in checkbox, and does not show that SMS checkbox elsewhere."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Omnisend compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Omnisend for WooCommerce is active."
      }
    },
    {
      "@type": "Question",
      "name": "Who subscribes the customer to the Omnisend newsletter?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The checkbox uses Omnisend's field name. Omnisend reads that field when the order is submitted. The compatibility code does not call Omnisend to subscribe the customer."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Omnisend for WooCommerce

Fluid Checkout has compatibility code for Omnisend for WooCommerce, available since Lite 4.0.4. Fluid Checkout places the Omnisend newsletter checkbox after the contact fields at checkout. The checkbox follows the Omnisend settings for enabling it, its consent text and whether it is preselected. Fluid Checkout PRO includes the same compatibility code and adds no Omnisend code of its own.

We recommend that you check the newsletter checkbox on a staging site before going live.

## Compatibility with Omnisend for WooCommerce

The compatibility code loads automatically when Omnisend for WooCommerce is active.

- Newsletter checkbox: Lite removes Omnisend's checkbox from its original place after the billing form and shows its own newsletter checkbox after the contact fields at checkout.
- Omnisend settings: the checkbox is shown only when Omnisend's checkout opt-in is enabled and the site is connected to Omnisend. It uses Omnisend's consent text. It is preselected if Omnisend is set to preselect it and the customer has not chosen a value yet.
- Unchecked checkbox: if the customer leaves the checkbox unchecked, it stays unchecked when the checkout updates.
- Saving the subscription: the checkbox uses Omnisend's field name. Omnisend reads that field when the order is submitted.

The compatibility code covers the email newsletter checkbox at checkout. It does not change Omnisend tracking or email campaigns.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Klaviyo](https://docs.fluidcheckout.com/compatibility/plugins/klaviyo/) and [Mailchimp for WooCommerce](https://docs.fluidcheckout.com/compatibility/plugins/mailchimp/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Omnisend newsletter checkbox after the contact fields | Yes, since 4.0.4 | Included from Lite |
| Checkbox follows the Omnisend settings | Yes, since 4.0.5 | Included from Lite |
| Additional Omnisend code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Omnisend for WooCommerce is active.

The checkbox follows Omnisend's own settings in the "Email Subscribers" section of Omnisend: "Add an opt-in checkbox to the checkout page", "Opt-in checkbox consent text" and "Preselect opt-in checkbox in the checkout page".

## Known issues

- SMS opt-in checkbox: the compatibility code removes Omnisend's original checkout output, which also includes Omnisend's optional SMS opt-in checkbox, and does not show that SMS checkbox elsewhere. If you use Omnisend's SMS opt-in, check the checkout on a staging site before going live.
- Checkbox not shown: the checkbox is not shown if Omnisend's checkout opt-in is disabled, the site is not connected to Omnisend, or the required Omnisend functions are unavailable.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `omnisend-connect`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Omnisend for WooCommerce?

It places the Omnisend newsletter checkbox after the contact fields at checkout. The checkbox follows the Omnisend settings for enabling it, its consent text and whether it is preselected.

### Is Omnisend for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite since 4.0.4. Fluid Checkout PRO includes all Lite features and adds no Omnisend code of its own.

### Where does the Omnisend newsletter checkbox appear at checkout?

It appears after the contact fields at checkout, instead of after the billing form.

### Does the Omnisend SMS opt-in checkbox appear at checkout?

No. The compatibility code removes Omnisend's original checkout output, which also includes the optional SMS opt-in checkbox, and does not show that SMS checkbox elsewhere.

### Do I need to turn on the Omnisend compatibility code?

No. It loads automatically when Omnisend for WooCommerce is active.

### Who subscribes the customer to the Omnisend newsletter?

The checkbox uses Omnisend's field name. Omnisend reads that field when the order is submitted. The compatibility code does not call Omnisend to subscribe the customer.
