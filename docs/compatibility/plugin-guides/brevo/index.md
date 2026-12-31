---
title: "Brevo for WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Brevo for WooCommerce, formerly Sendinblue. By default, the Brevo signup checkbox moves next to the contact fields."
sidebar_label: "Brevo"
slug: /plugins/brevo
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Brevo for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It shows the Brevo signup checkbox at checkout and keeps Brevo's label and preselected setting. By default, it moves the checkbox next to the contact fields."
      }
    },
    {
      "@type": "Question",
      "name": "Is Brevo for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite since 2.0.1. Fluid Checkout PRO includes all Lite features and adds no Brevo code of its own."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the Brevo signup checkbox in the location chosen in Brevo?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Turn off \"Move the sign up checkbox to the contact step\". In WP Admin > Fluid Checkout > Settings, open \"Integrations\", then \"Sendinblue - WooCommerce Email Marketing\" > \"Sign up checkbox position\". Save the changes."
      }
    },
    {
      "@type": "Question",
      "name": "Does this page cover Sendinblue?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Brevo is the current name of Sendinblue. The settings label still uses the name Sendinblue."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Brevo compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Brevo for WooCommerce is active."
      }
    },
    {
      "@type": "Question",
      "name": "Where do I control whether the Brevo signup checkbox is preselected?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Whether the signup checkbox appears, and its label and preselected state, come from Brevo's own settings. If Brevo 3.0.0 or later has no label, \"Add me to the newsletter\" is used."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Brevo for WooCommerce

Fluid Checkout has compatibility code for Brevo for WooCommerce, formerly Sendinblue, available since Lite 2.0.1. By default, Fluid Checkout moves the Brevo signup checkbox next to the contact fields. You can turn off "Move the sign up checkbox to the contact step" to keep the location chosen in Brevo. Fluid Checkout PRO includes the same compatibility code and adds no Brevo code of its own.

We recommend that you check the signup checkbox on a staging site before going live.

## Compatibility with Brevo for WooCommerce

The compatibility code loads automatically when Brevo for WooCommerce is active.

- Newsletter checkbox: Lite replaces Brevo's checkbox at checkout. It keeps Brevo's label and preselected setting.
- Default position: by default, the checkbox moves next to the contact fields, regardless of the display location chosen in Brevo, such as billing, order notes or terms and conditions.
- Order notes summary: when Brevo shows the checkbox in the order notes and the option to move it is off, the checked checkbox is added to the order notes summary.
- Brevo versions: the compatibility code has separate handling for Brevo versions earlier than 3.0.0 and for versions 3.0.0 and later.

Whether the checkbox appears, and its label and preselected state, come from Brevo's own settings. If Brevo 3.0.0 or later has no label, "Add me to the newsletter" is used. The compatibility code does not change Brevo's email campaigns or other tracking features.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Klaviyo](https://docs.fluidcheckout.com/compatibility/plugins/klaviyo/) and [Mailchimp for WooCommerce](https://docs.fluidcheckout.com/compatibility/plugins/mailchimp/).

![Integrations settings showing "Sendinblue - WooCommerce Email Marketing" and "Sign up checkbox position".](./img/brevo-integrations-settings.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Brevo signup checkbox at checkout | Yes, since 2.0.1 | Included from Lite |
| Checkbox moved next to the contact fields by default | Yes | Included from Lite |
| Additional Brevo code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Brevo for WooCommerce is active.

One setting controls where the checkbox appears. In WP Admin > Fluid Checkout > Settings, under "Integrations" > "Sendinblue - WooCommerce Email Marketing" > "Sign up checkbox position", the checkbox "Move the sign up checkbox to the contact step" is on by default. The admin label uses the former name Sendinblue.

To keep the location chosen in Brevo:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Open "Integrations".
3. Under "Sendinblue - WooCommerce Email Marketing" > "Sign up checkbox position", turn off "Move the sign up checkbox to the contact step".
4. Save the changes.

## Known issues

- Checkbox not shown: the checkbox is shown only when Brevo's signup option is enabled.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-sendinblue-newsletter-subscription`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Brevo for WooCommerce?

It shows the Brevo signup checkbox at checkout and keeps Brevo's label and preselected setting. By default, it moves the checkbox next to the contact fields.

### Is Brevo for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite since 2.0.1. Fluid Checkout PRO includes all Lite features and adds no Brevo code of its own.

### How do I keep the Brevo signup checkbox in the location chosen in Brevo?

Turn off "Move the sign up checkbox to the contact step". In WP Admin > Fluid Checkout > Settings, open "Integrations", then "Sendinblue - WooCommerce Email Marketing" > "Sign up checkbox position". Save the changes.

### Does this page cover Sendinblue?

Yes. Brevo is the current name of Sendinblue. The settings label still uses the name Sendinblue.

### Do I need to turn on the Brevo compatibility code?

No. It loads automatically when Brevo for WooCommerce is active.

### Where do I control whether the Brevo signup checkbox is preselected?

Whether the signup checkbox appears, and its label and preselected state, come from Brevo's own settings. If Brevo 3.0.0 or later has no label, "Add me to the newsletter" is used.
