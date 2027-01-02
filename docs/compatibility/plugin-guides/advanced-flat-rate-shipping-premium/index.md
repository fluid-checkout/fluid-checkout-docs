---
title: "Advanced Flat Rate Shipping Premium with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Advanced Flat Rate Shipping For WooCommerce Premium by Dotstore. See how it shows shipping tooltips and subtitles."
sidebar_label: "Advanced Flat Rate Shipping Premium"
slug: /plugins/advanced-flat-rate-shipping-premium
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
        "name": "Is Advanced Flat Rate Shipping For WooCommerce Premium compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.1.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.1.2."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the shipping method tooltip appear?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the shipping method's display type is tooltip, Lite moves the plugin's tooltip into the shipping method label. When the display type is subtitle, Lite shows the subtitle after the shipping rate. PRO includes the same changes."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the estimated delivery shown?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adds the estimated delivery to the shipping method description. If a description already exists, the estimated delivery appears on a new line."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO apply the shipping method styles to the cart page?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. PRO loads the shipping method and tooltip styles on the cart page as well."
        }
      },
      {
        "@type": "Question",
        "name": "Does this page cover the free Dotstore flat rate shipping plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. This page covers Advanced Flat Rate Shipping For WooCommerce Premium. The free edition, Flat Rate Shipping Method for WooCommerce, is a separate product with its own guide."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Advanced Flat Rate Shipping For WooCommerce Premium compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when the Dotstore premium plugin is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Advanced Flat Rate Shipping For WooCommerce Premium

Fluid Checkout has compatibility code for Advanced Flat Rate Shipping For WooCommerce Premium by Dotstore, available since Lite 4.1.2. Fluid Checkout moves the Advanced Flat Rate Shipping For WooCommerce Premium tooltip into the shipping method label, and shows the subtitle and estimated delivery. Fluid Checkout PRO applies the same styles to its cart page.

We recommend that you check the shipping method tooltips, subtitles and estimated delivery on a staging site before going live. Use the client's premium plugin and each display type the client uses. This page is based on our compatibility code.

## Compatibility with Advanced Flat Rate Shipping For WooCommerce Premium

The compatibility code loads automatically when the Dotstore premium plugin is active. The plugin folder must keep its original name, `advanced-flat-rate-shipping-for-woocommerce-premium`.

- Shipping method tooltips: when the shipping method's display type is tooltip, Lite moves the plugin's tooltip into the shipping method label.
- Combined shipping tooltip: for combined shipping methods, Lite rebuilds the tooltip with the plugin's combined shipping label, whose default is "Combine Shipping".
- Shipping method subtitles: when the shipping method's display type is subtitle, Lite shows the plugin's subtitle after the shipping rate.
- Estimated delivery: Lite adds the shipping method's estimated delivery to its description, on a new line if a description already exists.
- Cart shipping method label: Lite removes the change that the shipping plugin makes to the full shipping method label on the cart.
- Styles: Lite adds checkout styles for the shipping methods, including tooltips. PRO also loads those styles on the cart page.

Flat Rate Shipping Method for WooCommerce is a separate product with its own guide: [Flat Rate Shipping compatibility](https://docs.fluidcheckout.com/compatibility/plugins/flat-rate-shipping/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Advanced Flat Rate Shipping For WooCommerce Premium | Yes, since 4.1.2 | Included from Lite; additional PRO code since 3.1.2 |
| Tooltips, including combined shipping | Yes | Included from Lite |
| Subtitles and estimated delivery | Yes | Included from Lite |
| Shipping method styles | Checkout styles | Checkout styles from Lite, also applied on the PRO cart page |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when the Dotstore premium plugin is active.

The Dotstore shipping method settings choose a display type for each method, either tooltip or subtitle. If the shipping method has no display type saved, Lite treats it as a tooltip.

The combined shipping label defaults to "Combine Shipping".

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Advanced Flat Rate Shipping For WooCommerce Premium compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.1.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.1.2.

### Where does the shipping method tooltip appear?

When the shipping method's display type is tooltip, Lite moves the plugin's tooltip into the shipping method label. When the display type is subtitle, Lite shows the subtitle after the shipping rate. PRO includes the same changes.

### Where is the estimated delivery shown?

Lite adds the estimated delivery to the shipping method description. If a description already exists, the estimated delivery appears on a new line.

### Does PRO apply the shipping method styles to the cart page?

Yes. PRO loads the shipping method and tooltip styles on the cart page as well.

### Does this page cover the free Dotstore flat rate shipping plugin?

No. This page covers Advanced Flat Rate Shipping For WooCommerce Premium. The free edition, Flat Rate Shipping Method for WooCommerce, is a separate product with its own guide.

### Do I need to turn on the Advanced Flat Rate Shipping For WooCommerce Premium compatibility code?

No. It loads automatically when the Dotstore premium plugin is active.
