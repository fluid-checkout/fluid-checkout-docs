---
title: "Bluehost Plugin Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for The Bluehost Plugin by Bluehost. See how it changes shipping fields and how PRO keeps coupons on the cart page."
sidebar_label: "The Bluehost Plugin"
slug: /plugins/bluehost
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
        "name": "Is The Bluehost Plugin compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.1.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.4."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show a shipping email field at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Enable \"Enable custom shipping email field\" under \"Integrations\" > \"The Bluehost Plugin\" > \"Custom fields\". This adds a required shipping \"Email Address\" field. The setting is off by default, and the shipping email field is not shown unless you enable it."
        }
      },
      {
        "@type": "Question",
        "name": "What happens to the Bluehost shipping phone field?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It is always removed. Lite and PRO use their own shipping phone field instead."
        }
      },
      {
        "@type": "Question",
        "name": "Are coupons available on the cart page with The Bluehost Plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the PRO cart page, PRO removes the Bluehost change that disables coupons on the cart. Lite does not change the cart page for this plugin."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_bluehost-wordpress-plugin controls the Lite compatibility code, and fc_pro_enable_compat_plugin_bluehost-wordpress-plugin controls the PRO compatibility code. Both are enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on The Bluehost Plugin compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when The Bluehost Plugin is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with The Bluehost Plugin

Fluid Checkout has compatibility code for The Bluehost Plugin by Bluehost, available since Lite 3.1.5. Fluid Checkout removes the checkout field changes made by The Bluehost Plugin, and lets you add back the shipping email field. Fluid Checkout PRO keeps the coupon field on the cart page when The Bluehost Plugin is active.

We recommend that you check the shipping fields at checkout on a staging site before going live, with your chosen shipping email setting. If you enable the custom shipping email field, place a test order and check that the shipping email appears in the order admin. With PRO, check that customers can use a coupon on the cart page.

## Compatibility with The Bluehost Plugin

The compatibility code loads automatically when The Bluehost Plugin is active. The plugin folder must keep its original name, `bluehost-wordpress-plugin`.

- Billing and shipping order: Lite removes the Bluehost change that swaps billing and shipping fields when WooCommerce's "Shipping destination" setting is "Default to customer shipping address".
- Shipping phone field: Lite always removes the Bluehost shipping phone field and uses its own shipping phone field instead.
- Shipping email field: the Bluehost shipping email field is not shown by default. You can add a required shipping "Email Address" field by enabling "Enable custom shipping email field".
- Saved shipping email: when the custom shipping email field is enabled, Lite saves that email address with the order, shows it in the order admin and includes it in the shipping address review text.
- Removed Bluehost fields: when Lite removes the Bluehost shipping phone and shipping email fields, it also removes their saving and their display in the order admin.
- PRO cart page: PRO removes the Bluehost changes that disable coupons on the cart and hide the cart notice banner.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Integrations settings with "Enable custom shipping email field" for The Bluehost Plugin.](./img/bluehost-wordpress-plugin-integrations-settings.webp)

![Checkout shipping address with the shipping email field enabled.](./img/bluehost-wordpress-plugin-checkout-shipping-email.webp)

![PRO cart page with the coupon field available while The Bluehost Plugin is active.](./img/bluehost-wordpress-plugin-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for The Bluehost Plugin | Yes, since 3.1.5 | Included from Lite; additional PRO code since 2.1.4 |
| Billing and shipping order | Yes | Included from Lite |
| Shipping phone and email fields | Yes | Included from Lite |
| Custom shipping email field | Yes, when the custom shipping email field is enabled; this setting is off by default | Included from Lite |
| Coupons and notice banner on the cart page | No change | Removes the Bluehost changes that disable coupons and hide the cart notice banner |

## Recommended settings

The compatibility code loads automatically when The Bluehost Plugin is active.

The shipping email setting is in WP Admin > Fluid Checkout > Settings:

- "Integrations" > "The Bluehost Plugin" > "Custom fields" > "Enable custom shipping email field": off by default. Turn it on through the settings screen. When enabled, checkout adds a required shipping "Email Address" field.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is The Bluehost Plugin compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.1.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.4.

### How do I show a shipping email field at checkout?

Enable "Enable custom shipping email field" under "Integrations" > "The Bluehost Plugin" > "Custom fields". This adds a required shipping "Email Address" field. The setting is off by default, and the shipping email field is not shown unless you enable it.

### What happens to the Bluehost shipping phone field?

It is always removed. Lite and PRO use their own shipping phone field instead.

### Are coupons available on the cart page with The Bluehost Plugin?

On the PRO cart page, PRO removes the Bluehost change that disables coupons on the cart. Lite does not change the cart page for this plugin.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_enable_compat_plugin_bluehost-wordpress-plugin controls the Lite compatibility code, and fc_pro_enable_compat_plugin_bluehost-wordpress-plugin controls the PRO compatibility code. Both are enabled by default.

### Do I need to turn on The Bluehost Plugin compatibility code?

No. It loads automatically when The Bluehost Plugin is active.
