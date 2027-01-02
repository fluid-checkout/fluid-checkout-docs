---
title: "ActiveCampaign for WooCommerce and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for ActiveCampaign for WooCommerce. See how PRO keeps cart quantity updates working for guests without an email."
sidebar_label: "ActiveCampaign"
slug: /plugins/activecampaign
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
        "name": "Is compatibility with ActiveCampaign for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for ActiveCampaign for WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "What does the compatibility code do for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, it keeps cart quantity updates working for guest customers who have not entered an email address. ActiveCampaign still receives the cart update, so cart tracking continues."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when this plugin is active in its original folder and PRO is installed. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_activecampaign-for-woocommerce controls it and is enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code add its own styles?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. There are no dedicated styles for this compatibility code."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with ActiveCampaign for WooCommerce

Fluid Checkout PRO has compatibility code for ActiveCampaign for WooCommerce by ActiveCampaign, available since PRO 5.0.0. It keeps cart quantity updates working for guest customers who have not entered an email address, while ActiveCampaign still receives the cart update. Fluid Checkout Lite has no compatibility code for ActiveCampaign for WooCommerce.

We recommend that you check the PRO cart on a staging site before going live.

## Compatibility with this plugin

This compatibility code requires PRO. It loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Cart quantity updates (PRO): ActiveCampaign tracks cart updates. When a customer has no email address, ActiveCampaign's response can make a successful quantity update appear to fail. PRO still passes the cart update to ActiveCampaign, so cart tracking continues, but keeps the original result of the cart update.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO cart page as a guest customer without an email address, after changing an item quantity.](./img/activecampaign-pro-cart-guest-quantity.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | None | Yes, since 5.0.0 |
| Cart quantity updates for customers without an email address | No dedicated code | Keeps successful quantity updates from appearing to fail, while ActiveCampaign still receives the cart update |

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically when this plugin is active and PRO is installed.

Before going live: on a staging site, open the PRO cart as a guest customer who has not entered an email address. Change an item quantity and check that the update succeeds. Repeat as a customer with an email address. Use a test email address for the customer on the staging site, and check in ActiveCampaign that the staging cart is recorded as expected.

## Known issues

- Lite: Lite has no compatibility code for this plugin.
- Availability of the change: PRO applies this change only when it finds ActiveCampaign's cart tracking among the registered hooks. Check cart quantity updates on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `activecampaign-for-woocommerce`. Check the plugin folder and the PRO cart on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with ActiveCampaign for WooCommerce included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for ActiveCampaign for WooCommerce.

### What does the compatibility code do for this plugin?

With PRO, it keeps cart quantity updates working for guest customers who have not entered an email address. ActiveCampaign still receives the cart update, so cart tracking continues.

### Do I need to turn on compatibility with this plugin?

No. It loads automatically when this plugin is active in its original folder and PRO is installed. There is no admin setting that turns it on or off.

### Can a developer turn off the compatibility code for this plugin?

Yes. The developer filter fc_pro_enable_compat_plugin_activecampaign-for-woocommerce controls it and is enabled by default.

### Does this compatibility code add its own styles?

No. There are no dedicated styles for this compatibility code.
