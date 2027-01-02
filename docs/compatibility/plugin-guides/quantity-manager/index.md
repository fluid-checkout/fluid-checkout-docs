---
title: "Barn2 Quantity Manager Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Quantity Manager by Barn2 Plugins. See how PRO affects quantity fields when editing at checkout."
sidebar_label: "Quantity Manager"
slug: /plugins/quantity-manager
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
        "name": "Is WooCommerce Quantity Manager compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 1.6.3. Fluid Checkout Lite has no compatibility code for WooCommerce Quantity Manager."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO change in the quantity fields at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When \"Enable editing cart items at checkout\" is enabled, PRO stops Barn2 from replacing the quantity field value with its default quantity or adjusting that value to a quantity step. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO change the Barn2 minimum, maximum and step rules?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO affects only the value displayed in the quantity field at checkout."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code change the cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It applies only at checkout."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the WooCommerce Quantity Manager compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when the Barn2 plugin is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover WooCommerce Quantity Discounts, Rules & Swatches?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. That plugin uses the folder woocommerce-quantity-manager-pro and has separate compatibility code in Lite, which PRO also includes. This page covers WooCommerce Quantity Manager by Barn2 Plugins."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Quantity Manager

Fluid Checkout PRO has compatibility code for WooCommerce Quantity Manager by Barn2 Plugins, available since PRO 1.6.3. When customers can edit cart items at checkout, PRO prevents Barn2 from replacing the quantity with its default quantity. Fluid Checkout Lite has no compatibility code for WooCommerce Quantity Manager.

We recommend that you use a staging site to check the quantity fields on the PRO checkout before going live. Use a product whose quantity in the cart differs from the Barn2 default quantity.

## Compatibility with WooCommerce Quantity Manager

This compatibility code requires PRO. The compatibility code loads automatically when the Barn2 plugin is active and PRO is installed. The plugin folder must keep its original name, `woocommerce-quantity-manager`.

- Quantity field at checkout: when "Enable editing cart items at checkout" is enabled, PRO stops Barn2 from replacing the quantity field value with its configured default quantity.
- Quantity steps: under the same setting, PRO stops Barn2 from adjusting the quantity field value to a quantity step at checkout.
- Minimum, maximum and step rules: PRO does not change these Barn2 rules. It affects only the value displayed in the quantity field.

This behavior requires "Enable editing cart items at checkout", which is off by default. When this setting is off, PRO makes no change to the quantity fields. This compatibility code changes quantity fields only at checkout.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Quantity Manager | No dedicated code | Yes, since 1.6.3 |
| Quantity field at checkout | No dedicated code | Prevents Barn2 from replacing or adjusting the displayed quantity value when editing cart items at checkout is enabled, which is off by default |
| Minimum, maximum and step rules | No dedicated code | Not changed |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when the Barn2 plugin is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings:

- PRO "Checkout" > "Cart items" > "Enable editing cart items at checkout": off by default. Required for this compatibility behavior.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is WooCommerce Quantity Manager compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 1.6.3. Fluid Checkout Lite has no compatibility code for WooCommerce Quantity Manager.

### What does PRO change in the quantity fields at checkout?

When "Enable editing cart items at checkout" is enabled, PRO stops Barn2 from replacing the quantity field value with its default quantity or adjusting that value to a quantity step. This setting is off by default.

### Does PRO change the Barn2 minimum, maximum and step rules?

No. PRO affects only the value displayed in the quantity field at checkout.

### Does this compatibility code change the cart page?

No. It applies only at checkout.

### Do I need to turn on the WooCommerce Quantity Manager compatibility code?

No. It loads automatically when the Barn2 plugin is active and PRO is installed.

### Does this compatibility code cover WooCommerce Quantity Discounts, Rules & Swatches?

No. That plugin uses the folder woocommerce-quantity-manager-pro and has separate compatibility code in Lite, which PRO also includes. This page covers WooCommerce Quantity Manager by Barn2 Plugins.
