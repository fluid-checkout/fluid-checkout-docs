---
title: "WooCommerce FedEx Shipping Pro and Fluid Checkout"
description: "Fluid Checkout has compatibility code for WooCommerce FedEx Shipping Pro. See how Lite moves the estimated delivery time into the shipping method description."
sidebar_label: "WooCommerce FedEx Shipping Pro"
slug: /plugins/fedex-shipping-pro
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
        "name": "Is compatibility with WooCommerce FedEx Shipping Pro included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Compatibility with WooCommerce FedEx Shipping Pro has been included in Fluid Checkout Lite since Lite 4.2.1. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for WooCommerce FedEx Shipping Pro."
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
        "name": "How do I show the estimated delivery time at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on the option under \"Show Delivery Date\" named \"Enable\", in the shipping method settings of the shipping plugin. It is off by default. Lite then shows the delivery time in the shipping method description for the shipping method with the ID wspf_fedex when the shipping rate has delivery time data."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the estimated delivery time shown at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite shows it in the shipping method description, instead of in the shipping method label, only for the shipping method with the ID wspf_fedex."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_woocommerce-shipping-pro-fedex controls it and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce FedEx Shipping Pro

Fluid Checkout has compatibility code for WooCommerce FedEx Shipping Pro by Techspawn, available since Lite 4.2.1. It shows the estimated delivery time in the shipping method description. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for WooCommerce FedEx Shipping Pro.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Shipping method setup (Lite): Lite initializes the shipping method of WooCommerce FedEx Shipping Pro earlier than that plugin does on its own.

Estimated delivery time (Lite):

- Removes the estimated delivery time that WooCommerce FedEx Shipping Pro adds to the shipping method label
- Adds the same delivery time to the shipping method description, only for the shipping method with the ID `wspf_fedex`
- Removes the first line break and opening small-text tags from the added delivery time

The delivery time appears for the shipping method with the ID `wspf_fedex`, when delivery dates are enabled in the shipping method settings and the shipping rate has delivery time data.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Shipping method setup and estimated delivery time | Yes | Same, PRO includes all Lite features |
| Additional compatibility code | Not applicable | PRO has no dedicated compatibility code for this plugin |

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

These settings are in the shipping method settings of WooCommerce FedEx Shipping Pro:

| Settings section | Setting | Default |
|---|---|---|
| "Show Delivery Date" | "Enable" | Off |

The same shipping method settings also contain "Delivery Date and Time Format".

Before going live: on a staging site, check the shipping method labels and descriptions at checkout, with delivery dates on and off. Use addresses in the shipping zones where you offer FedEx, and check that the selected delivery date format appears in the description.

## Known issues

- Delivery time: the delivery time does not appear in the shipping method description when "Show Delivery Date" is disabled, which is the default, or when the shipping rate has no delivery time data. Check the shipping methods on a staging site before going live.
- Plugin folder: the compatibility code for WooCommerce FedEx Shipping Pro loads only when the plugin folder keeps its original name, `woocommerce-shipping-pro-fedex`. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with WooCommerce FedEx Shipping Pro included in Fluid Checkout Lite or PRO?

Compatibility with WooCommerce FedEx Shipping Pro has been included in Fluid Checkout Lite since Lite 4.2.1. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for WooCommerce FedEx Shipping Pro.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### How do I show the estimated delivery time at checkout?

Turn on the option under "Show Delivery Date" named "Enable", in the shipping method settings of the shipping plugin. It is off by default. Lite then shows the delivery time in the shipping method description for the shipping method with the ID wspf_fedex when the shipping rate has delivery time data.

### Where is the estimated delivery time shown at checkout?

Lite shows it in the shipping method description, instead of in the shipping method label, only for the shipping method with the ID wspf_fedex.

### Can a developer turn off the compatibility code for this plugin?

Yes. The developer filter fc_enable_compat_plugin_woocommerce-shipping-pro-fedex controls it and is enabled by default.
