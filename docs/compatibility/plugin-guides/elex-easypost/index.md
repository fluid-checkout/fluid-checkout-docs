---
title: "ELEX EasyPost Shipping Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS). See where Lite shows the insurance checkbox."
sidebar_label: "ELEX EasyPost"
slug: /plugins/elex-easypost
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
        "name": "Is compatibility with ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) since Lite 4.1.0. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS)."
        }
      },
      {
        "@type": "Question",
        "name": "When does the insurance checkbox appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the shipping plugin's \"Insurance\" setting is \"Customer Choice\". The default is \"No Insurance\"."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the insurance checkbox appear?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite moves it from the billing fields to below the shipping packages and keeps its value in the session."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. There is no admin setting that turns this compatibility on or off."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS)

Fluid Checkout has compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) by ELEXtensions, available since Lite 4.1.0. It moves the optional shipping insurance checkbox from the billing fields to below the shipping packages. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

This page covers ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) in the folder `easypost-woocommerce-shipping`. There is no admin setting that turns this compatibility on or off.

Insurance checkbox (Lite): when the shipping plugin's "Insurance" setting is "Customer Choice", the shipping plugin adds the checkbox "Enable EasyPost Shipping Insurance". Lite removes this checkbox from the billing fields, keeps its value in the session and shows it below the shipping packages. These changes apply only when the shipping plugin's main component is present.

This page does not cover the separate plugin Multi-Carrier EasyPost Shipping Methods & Address Validation for WooCommerce.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 4.1.0 | Included from Lite; no dedicated code |
| Insurance checkbox | Moves the optional insurance checkbox from the billing fields to below the shipping packages | Included from Lite; no dedicated code |

## Recommended settings

No setting turns this compatibility on or off.

Shipping plugin setting:

| Setting | Options | Default |
|---|---|---|
| "Insurance" | "Customer Choice", "Mandatory" or "No Insurance" | "No Insurance" |

The shipping plugin adds the "Enable EasyPost Shipping Insurance" checkbox only when "Insurance" is set to "Customer Choice".

Before going live, if your site uses "Customer Choice", check on a staging site that the insurance checkbox appears below the shipping packages at checkout.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS) since Lite 4.1.0. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for ELEX EasyPost Shipping Plugin (UPS, FedEx, Canada Post & USPS).

### When does the insurance checkbox appear at checkout?

When the shipping plugin's "Insurance" setting is "Customer Choice". The default is "No Insurance".

### Where does the insurance checkbox appear?

Lite moves it from the billing fields to below the shipping packages and keeps its value in the session.

### Do I need to turn on compatibility with this plugin?

No. There is no admin setting that turns this compatibility on or off.
