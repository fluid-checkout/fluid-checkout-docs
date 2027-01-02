---
title: "SkyVerge Print Invoices Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge. See how PRO prints messages on SkyVerge packing slips."
sidebar_label: "Print Invoices/Packing Lists"
slug: /plugins/print-invoices-packing-lists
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
        "name": "Is WooCommerce Print Invoices/Packing Lists compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 1.3.0. Fluid Checkout Lite has no compatibility code for WooCommerce Print Invoices/Packing Lists."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO print on SkyVerge packing slips?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When \"Enable optimized packing slips templates\" is enabled, PRO prints your site's information message before the order table. For an order with a gift message, PRO prints the gift message and the sender first, followed by the information message. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "How does PRO change SkyVerge invoices?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When \"Enable optimized packing slips templates\" is enabled, PRO removes the \"Gift message:\" and \"Gift message from:\" rows from the invoice totals. Other totals stay. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Can a packing slip message include the website URL?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. You can use [siteurl] in the packing slips information message to print the current website URL."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the WooCommerce Print Invoices/Packing Lists compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when the SkyVerge plugin is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_woocommerce-pip controls the PRO compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Print Invoices/Packing Lists

Fluid Checkout PRO has compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge, available since PRO 1.3.0. With the packing slips setting enabled, which is off by default, PRO prints an information message or the customer's gift message on packing slips and removes gift message rows from invoices. Fluid Checkout Lite has no compatibility code for WooCommerce Print Invoices/Packing Lists.

We recommend that you check your SkyVerge packing slips and invoices on a staging site before going live. Use an order with a gift message and an order without one. Tell the client that the packing slip shows a message only when there is an information message or a gift message.

## Compatibility with WooCommerce Print Invoices/Packing Lists

This compatibility code requires PRO. The compatibility code loads automatically when the SkyVerge plugin is active and PRO is installed. The plugin folder must keep its original name, `woocommerce-pip`.

- Packing slips settings: PRO makes the "Packing slips" section available under "Integrations" in the PRO settings.
- Packing slip message: when "Enable optimized packing slips templates" is enabled, PRO prints a message box at the start of the SkyVerge packing slip, before the order table. The box shows your site's information message.
- Gift messages on packing slips: for an order with a gift message, PRO shows the gift message and the sender in that box, and moves your site's information message below them.
- Empty messages: PRO prints no message box on the packing slip when the information message is empty and the order has no gift message.
- Invoices: when "Enable optimized packing slips templates" is enabled, PRO removes the "Gift message:" and "Gift message from:" rows from the SkyVerge invoice totals. Other totals stay.

The document changes require "Enable optimized packing slips templates", which is off by default. When this setting is off, PRO changes neither the SkyVerge packing slips nor the SkyVerge invoices.

[WooCommerce PDF Invoices & Packing Slips compatibility](https://docs.fluidcheckout.com/compatibility/plugins/woocommerce-pdf-invoices-packing-slips/) covers a separate plugin by another developer.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO packing slips settings with an information message.](./img/woocommerce-pip-pro-packing-slips-settings.webp)

![SkyVerge packing slip with the information message printed before the order table.](./img/woocommerce-pip-pro-packing-slip.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Print Invoices/Packing Lists | No dedicated code | Yes, since 1.3.0 |
| Packing slips settings | No dedicated code | Makes the "Packing slips" section available when the SkyVerge plugin is active |
| Packing slip message box | No dedicated code | Prints an information message or the customer's gift message when optimized packing slips are enabled, which is off by default |
| Invoices | No dedicated code | Removes gift message rows from invoice totals when optimized packing slips are enabled, which is off by default |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when the SkyVerge plugin is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings:

- PRO "Integrations" > "Packing slips" > "Enable optimized packing slips templates": off by default. Controls all document changes of this compatibility code.
- PRO "Integrations" > "Packing slips" > "Information message printed on the packing slips. May be replaced with the gift message for orders with a gift message added. You can use [siteurl] to print the current website URL.": empty by default.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is WooCommerce Print Invoices/Packing Lists compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 1.3.0. Fluid Checkout Lite has no compatibility code for WooCommerce Print Invoices/Packing Lists.

### What does PRO print on SkyVerge packing slips?

When "Enable optimized packing slips templates" is enabled, PRO prints your site's information message before the order table. For an order with a gift message, PRO prints the gift message and the sender first, followed by the information message. This setting is off by default.

### How does PRO change SkyVerge invoices?

When "Enable optimized packing slips templates" is enabled, PRO removes the "Gift message:" and "Gift message from:" rows from the invoice totals. Other totals stay. This setting is off by default.

### Can a packing slip message include the website URL?

Yes. You can use [siteurl] in the packing slips information message to print the current website URL.

### Do I need to turn on the WooCommerce Print Invoices/Packing Lists compatibility code?

No. It loads automatically when the SkyVerge plugin is active and PRO is installed.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_pro_enable_compat_plugin_woocommerce-pip controls the PRO compatibility code and is enabled by default.
