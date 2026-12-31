---
title: "WooCommerce Correios Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WooCommerce Correios. See how the Correios delivery estimate appears with each Correios shipping method."
sidebar_label: "WooCommerce Correios"
slug: /plugins/correios
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for WooCommerce Correios?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When a Correios shipping rate has a delivery estimate, Lite shows that estimate as the description of the shipping method, in working days."
      }
    },
    {
      "@type": "Question",
      "name": "Is WooCommerce Correios compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite includes it since 1.2.0. Fluid Checkout PRO includes all Lite features and adds no WooCommerce Correios code of its own."
      }
    },
    {
      "@type": "Question",
      "name": "What happens if a Correios shipping method has no delivery estimate?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "If the shipping rate has no delivery estimate, or the value is zero, the existing description of the shipping method stays as it is."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code change Correios shipping rates or delivery times?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. WooCommerce Correios still calculates shipping rates and delivery times. The compatibility code only changes how the delivery estimate is displayed."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the WooCommerce Correios compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when WooCommerce Correios is active."
      }
    },
    {
      "@type": "Question",
      "name": "Does a customization of the Correios delivery estimate text change what customers see?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Custom changes that developers make through the Correios filter woocommerce_correios_get_estimating_delivery do not change this description. The compatibility code builds the description itself."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Correios

Fluid Checkout has compatibility code for WooCommerce Correios by Claudio Sanches, available since Lite 1.2.0. Fluid Checkout shows the Correios delivery estimate in working days with each Correios shipping method. Fluid Checkout PRO includes the same compatibility code and adds no WooCommerce Correios code of its own.

We recommend that you check the Correios delivery estimates on a staging site before going live. Enter several Brazilian postcodes at checkout, including one that Correios cannot serve, and check that the delivery estimates change with the postcode. Check both English and Brazilian Portuguese, a shipping method without an estimate, and another shipping method to confirm that its description is unchanged.

## Compatibility with WooCommerce Correios

The compatibility code loads automatically when WooCommerce Correios is active.

- Delivery estimate: instead of showing the Correios delivery estimate after the shipping rate, Lite shows it as the description of the shipping method, for example "Delivery within 3 working days" or "Delivery within 1 working day".
- No estimate: if the shipping rate has no delivery estimate, or the value is zero, Lite keeps the existing description.
- Translation: the delivery estimate uses the translations of the WooCommerce Correios plugin.
- Shipping calculation: WooCommerce Correios still calculates shipping rates and delivery times.

The current name of this plugin is "Claudio Sanches - Correios for WooCommerce".

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Flexible Shipping](https://docs.fluidcheckout.com/compatibility/plugins/flexible-shipping/) and [Packlink PRO Shipping](https://docs.fluidcheckout.com/compatibility/plugins/packlink-pro-shipping/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Correios delivery estimate as the shipping method description | Yes, since 1.2.0 | Included from Lite |
| Shipping rates and delivery times | No change | No change |
| Additional WooCommerce Correios code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Correios is active.

## Known issues

- Other shipping descriptions: when a Correios delivery estimate exists, Lite replaces the existing description of that shipping method with the estimate. If your site uses custom descriptions for Correios shipping methods, check them on a staging site before going live.
- Customized Correios estimates: custom changes that developers make through the Correios filter woocommerce_correios_get_estimating_delivery do not change this description. If your site customizes the Correios delivery estimate, check the description on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-correios`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Correios?

When a Correios shipping rate has a delivery estimate, Lite shows that estimate as the description of the shipping method, in working days.

### Is WooCommerce Correios compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes it since 1.2.0. Fluid Checkout PRO includes all Lite features and adds no WooCommerce Correios code of its own.

### What happens if a Correios shipping method has no delivery estimate?

If the shipping rate has no delivery estimate, or the value is zero, the existing description of the shipping method stays as it is.

### Does the compatibility code change Correios shipping rates or delivery times?

No. WooCommerce Correios still calculates shipping rates and delivery times. The compatibility code only changes how the delivery estimate is displayed.

### Do I need to turn on the WooCommerce Correios compatibility code?

No. It loads automatically when WooCommerce Correios is active.

### Does a customization of the Correios delivery estimate text change what customers see?

No. Custom changes that developers make through the Correios filter woocommerce_correios_get_estimating_delivery do not change this description. The compatibility code builds the description itself.
