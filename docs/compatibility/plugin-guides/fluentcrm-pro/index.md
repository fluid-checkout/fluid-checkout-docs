---
title: "FluentCRM Pro Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for FluentCRM Pro. See where Lite places the newsletter checkbox, when it appears and how customer choices are saved."
sidebar_label: "FluentCRM Pro"
slug: /plugins/fluentcrm-pro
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
        "name": "Is compatibility with FluentCRM Pro included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Compatibility with FluentCRM Pro has been included in Fluid Checkout Lite since Lite 3.1.9. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for FluentCRM Pro."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Why is the newsletter checkbox not showing at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The checkbox appears only when FluentCRM Pro's checkout subscription option is enabled. FluentCRM Pro can also hide it from already subscribed contacts. The checkbox changes require that plugin's WooCommerce integration to be registered."
        }
      },
      {
        "@type": "Question",
        "name": "Where can I change the newsletter checkbox label?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Change it in the settings of FluentCRM Pro. With version 2.9.0 or later, Lite displays the checkbox using that plugin's label settings."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover the free edition of this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. This compatibility code is for FluentCRM Pro. The free edition's folder does not load it."
        }
      },
      {
        "@type": "Question",
        "name": "Can the newsletter checkbox be checked automatically?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The checkbox follows FluentCRM Pro's options to hide the checkbox from already subscribed contacts and to check it automatically. Configure these in FluentCRM Pro."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with FluentCRM Pro

Fluid Checkout has compatibility code for FluentCRM Pro, available since Lite 3.1.9. Fluid Checkout places the FluentCRM Pro newsletter checkbox in the checkout contact section. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for FluentCRM Pro.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Newsletter checkbox (Lite): when the WooCommerce integration of FluentCRM Pro is registered:

- Lite moves FluentCRM Pro's checkout subscription checkbox to the contact section, after the contact fields.
- With FluentCRM Pro 2.9.0 or later, Lite displays the checkbox using that plugin's label settings. With older versions, Lite moves FluentCRM Pro's own checkbox.
- The checkbox appears only when FluentCRM Pro's checkout subscription option is enabled. Lite follows that plugin's options to hide the checkbox from already subscribed contacts and to check it automatically.

Saving the choice (Lite): when the customer places the order, Lite includes the checkbox value in the submitted data. If the submitted data does not contain it, Lite uses the saved checkout value.

Privacy notice (Lite): Lite gives FluentCRM Pro's privacy notice for carts that were not completed the same style as checkout field descriptions.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout contact section with the newsletter checkbox.](./img/checkout-newsletter-checkbox.webp)

![Checkout with the privacy notice for carts that were not completed.](./img/checkout-privacy-notice.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Newsletter checkbox, saving the customer's choice and privacy notice | Yes | Same, PRO includes all Lite features |
| Additional compatibility code | Not applicable | PRO has no dedicated compatibility code for this plugin |

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

Configure the checkbox label and visibility in FluentCRM Pro.

Before going live: on a staging site, check the newsletter checkbox for new and already subscribed contacts, and place test orders with the checkbox checked and unchecked to check that each choice is saved. If you enable automatic checking of the checkbox, uncheck it and update the checkout to see how the checkbox behaves.

## Known issues

- Newsletter checkbox: the checkbox changes apply only when the WooCommerce integration of FluentCRM Pro is registered. Check the checkout contact section on a staging site before going live.
- Plugin folder: the compatibility code is for FluentCRM Pro and loads only when the plugin folder keeps its original name, `fluentcampaign-pro`. The free edition's folder does not load it. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with FluentCRM Pro included in Fluid Checkout Lite or PRO?

Compatibility with FluentCRM Pro has been included in Fluid Checkout Lite since Lite 3.1.9. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for FluentCRM Pro.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### Why is the newsletter checkbox not showing at checkout?

The checkbox appears only when FluentCRM Pro's checkout subscription option is enabled. FluentCRM Pro can also hide it from already subscribed contacts. The checkbox changes require that plugin's WooCommerce integration to be registered.

### Where can I change the newsletter checkbox label?

Change it in the settings of FluentCRM Pro. With version 2.9.0 or later, Lite displays the checkbox using that plugin's label settings.

### Does this compatibility code cover the free edition of this plugin?

No. This compatibility code is for FluentCRM Pro. The free edition's folder does not load it.

### Can the newsletter checkbox be checked automatically?

The checkbox follows FluentCRM Pro's options to hide the checkbox from already subscribed contacts and to check it automatically. Configure these in FluentCRM Pro.
