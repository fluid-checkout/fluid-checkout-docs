---
title: "Min Max Step Quantity Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for Min Max Step Quantity Limits Manager for WooCommerce by WPFactory. See how the free and Pro editions differ."
sidebar_label: "Min Max Step Quantity"
slug: /plugins/min-max-step-quantity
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
        "name": "Is Min Max Step Quantity Limits Manager for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO. The compatibility code for the WPFactory Pro edition is available since PRO 3.0.6, and the compatibility code for the free WPFactory plugin since PRO 3.1.2. Fluid Checkout Lite has no compatibility code for Min Max Step Quantity Limits Manager for WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO do with the WPFactory Pro edition?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO sets the number of decimal places in its cart quantity field from the decimal quantity settings of the WPFactory Pro edition."
        }
      },
      {
        "@type": "Question",
        "name": "Does the free WPFactory plugin 5.5.3 work with PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. In version 5.1.1, the free WPFactory plugin 5.5.3 causes a fatal error on the PRO cart page when PRO \"Enable cart page optimizations\" is enabled, which is on by default. PRO also cannot read the free plugin's dropdown and decimal quantity settings. The WPFactory Pro edition 5.0.5 does not cause this error."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_product-quantity-for-woocommerce controls the compatibility code for the free WPFactory plugin. The developer filter fc_pro_enable_compat_plugin_product-quantity-for-woocommerce-pro controls the compatibility code for the WPFactory Pro edition. Both are enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Min Max Step Quantity Limits Manager for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when either WPFactory edition is active and PRO is installed."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Min Max Step Quantity Limits Manager for WooCommerce

Fluid Checkout PRO has compatibility code for Min Max Step Quantity Limits Manager for WooCommerce by WPFactory and for its Pro edition. Fluid Checkout Lite has no compatibility code for this plugin. In version 5.1.1, the free WPFactory plugin 5.5.3 causes a fatal error on the PRO cart page when PRO "Enable cart page optimizations" is enabled, which is on by default.

We recommend that you check the PRO cart page and checkout on a staging site with your WPFactory edition before going live. Before rollout, check which WPFactory edition and version the client site uses. With the free plugin 5.5.3, do not hand over a site that combines it with PRO 5.1.1.

## Compatibility with Min Max Step Quantity Limits Manager for WooCommerce

This compatibility code requires PRO. The compatibility code loads automatically when either WPFactory edition is active and PRO is installed. The plugin folder must keep one of its original names: `product-quantity-for-woocommerce` for the free plugin or `product-quantity-for-woocommerce-pro` for the Pro edition.

- Pro edition decimal quantities: with Min Max Step Quantity Limits Manager for WooCommerce Pro, PRO reads the plugin's decimal quantity settings. PRO sets the number of decimal places in its cart quantity field from the plugin's minimum, maximum, default and step values, either general or per product.
- Pro edition scope: the compatibility code for the WPFactory Pro edition changes only decimal places. It does not apply the other quantity field changes.
- Free edition: PRO has separate compatibility code for the free WPFactory plugin. With the free plugin 5.5.3, this compatibility code causes a fatal error, described under Known issues.
- Cart page optimizations: the cart part of this compatibility code requires PRO "Cart" > "Enable cart page optimizations", which is on by default.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![WPFactory settings for minimum, maximum and step quantities.](./img/product-quantity-for-woocommerce-settings.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Min Max Step Quantity Limits Manager for WooCommerce | No dedicated code | Yes, since 3.1.2 |
| Compatibility code for Min Max Step Quantity Limits Manager for WooCommerce Pro | No dedicated code | Yes, since 3.0.6 |
| Free WPFactory plugin 5.5.3 | No dedicated code | Fatal error on the cart page in version 5.1.1 when cart page optimizations are enabled, which is on by default |
| Decimal quantities with the WPFactory Pro edition | No dedicated code | Sets the decimal places in the cart quantity field |

Lite has no compatibility code for this plugin. Use PRO to adjust decimal quantities with the WPFactory Pro edition. With the free plugin 5.5.3, PRO causes a fatal error on the cart page when PRO "Enable cart page optimizations" is enabled.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when either WPFactory edition is active and PRO is installed.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Enable cart page optimizations": on by default. Required for the cart part of this compatibility code.

## Known issues

- Fatal error with the free plugin: in version 5.1.1, when the free WPFactory plugin 5.5.3 is active, the PRO cart page fails with a fatal error if PRO "Enable cart page optimizations" is enabled. This setting is on by default. Fluid Checkout Lite and the WPFactory Pro edition 5.0.5 with PRO do not cause this error. With the free plugin 5.5.3, PRO also cannot read the plugin's dropdown and decimal quantity settings. Check the PRO cart page and checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Min Max Step Quantity Limits Manager for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO. The compatibility code for the WPFactory Pro edition is available since PRO 3.0.6, and the compatibility code for the free WPFactory plugin since PRO 3.1.2. Fluid Checkout Lite has no compatibility code for Min Max Step Quantity Limits Manager for WooCommerce.

### What does PRO do with the WPFactory Pro edition?

PRO sets the number of decimal places in its cart quantity field from the decimal quantity settings of the WPFactory Pro edition.

### Does the free WPFactory plugin 5.5.3 work with PRO?

No. In version 5.1.1, the free WPFactory plugin 5.5.3 causes a fatal error on the PRO cart page when PRO "Enable cart page optimizations" is enabled, which is on by default. PRO also cannot read the free plugin's dropdown and decimal quantity settings. The WPFactory Pro edition 5.0.5 does not cause this error.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_pro_enable_compat_plugin_product-quantity-for-woocommerce controls the compatibility code for the free WPFactory plugin. The developer filter fc_pro_enable_compat_plugin_product-quantity-for-woocommerce-pro controls the compatibility code for the WPFactory Pro edition. Both are enabled by default.

### Do I need to turn on the Min Max Step Quantity Limits Manager for WooCommerce compatibility code?

No. It loads automatically when either WPFactory edition is active and PRO is installed.
