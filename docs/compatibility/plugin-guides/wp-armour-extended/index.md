---
title: "WP Armour Extended Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WP Armour Extended by Dnesscarkey. See where Lite places the plugin's hidden anti-spam field in the checkout."
sidebar_label: "WP Armour Extended"
slug: /plugins/wp-armour-extended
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
        "name": "What does the compatibility code do for WP Armour Extended?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It moves the hidden WP Armour Extended anti-spam field from the billing section to the beginning of the checkout form contents."
        }
      },
      {
        "@type": "Question",
        "name": "Is WP Armour Extended compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Fluid Checkout Lite includes the compatibility code since 3.2.2. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WP Armour Extended."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code change the WP Armour Extended spam check?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. WP Armour Extended itself checks the checkout submission. Lite only moves its hidden field within the checkout form."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code change the WooCommerce registration form?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite changes only the field at checkout. WP Armour Extended still adds its own field to the WooCommerce registration form."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the WP Armour Extended compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when WP Armour Extended is active."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for WP Armour Extended?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_wp-armour-extended controls the Lite compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WP Armour Extended

Fluid Checkout has compatibility code for WP Armour Extended by Dnesscarkey, available since Lite 3.2.2. Fluid Checkout moves the plugin's hidden anti-spam field to the beginning of the checkout form. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WP Armour Extended.

We recommend that you place a test order with WP Armour Extended active on a staging site before going live. Test a guest checkout and, if your site allows it, a checkout that creates a customer account. Check that a normal order is created with each payment method your site uses.

## Compatibility with WP Armour Extended

The compatibility code loads automatically when WP Armour Extended is active.

- Hidden checkout field: Lite moves WP Armour Extended's hidden anti-spam field from the billing section to the beginning of the checkout form contents. The field stays inside the checkout form.
- Spam checks: the compatibility code does not change how WP Armour Extended checks checkout submissions. WP Armour Extended itself checks the checkout submission.
- Registration form: Lite does not change the WooCommerce registration form. WP Armour Extended still adds its own field there.

This page covers WP Armour Extended. There is no dedicated compatibility code for the free WP Armour plugin.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout form with WP Armour Extended active.](./img/wp-armour-extended-checkout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WP Armour Extended | Yes, since 3.2.2 | Included from Lite; no dedicated code |
| Hidden checkout field | Moved to the beginning of the checkout form contents | Included from Lite; no dedicated code |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WP Armour Extended is active.

The compatibility code moves the hidden field only when WP Armour Extended provides its checkout field.

## Known issues

- Disabled integration: if the WP Armour Extended integration with WooCommerce is disabled, or WP Armour Extended does not provide its checkout field, Lite does not move the field. Check the checkout on a staging site before going live.
- WP Armour plugin: there is no dedicated compatibility code for the free WP Armour plugin.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `wp-armour-extended`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WP Armour Extended?

It moves the hidden WP Armour Extended anti-spam field from the billing section to the beginning of the checkout form contents.

### Is WP Armour Extended compatibility included in Fluid Checkout Lite or PRO?

Fluid Checkout Lite includes the compatibility code since 3.2.2. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WP Armour Extended.

### Does the compatibility code change the WP Armour Extended spam check?

No. WP Armour Extended itself checks the checkout submission. Lite only moves its hidden field within the checkout form.

### Does the compatibility code change the WooCommerce registration form?

No. Lite changes only the field at checkout. WP Armour Extended still adds its own field to the WooCommerce registration form.

### Do I need to turn on the WP Armour Extended compatibility code?

No. It loads automatically when WP Armour Extended is active.

### Can a developer turn off the compatibility code for WP Armour Extended?

Yes. The developer filter fc_enable_compat_plugin_wp-armour-extended controls the Lite compatibility code and is enabled by default.
