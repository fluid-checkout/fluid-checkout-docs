---
title: "CurieRO Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for CurieRO. See how Lite and PRO move the pickup point dropdowns below the shipping packages and adapt their templates."
sidebar_label: "CurieRO"
slug: /plugins/curiero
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
        "name": "Is compatibility with CurieRO included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for CurieRO since Lite 1.6.1. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for CurieRO."
        }
      },
      {
        "@type": "Question",
        "name": "Where do the pickup dropdowns appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite shows them below the shipping packages."
        }
      },
      {
        "@type": "Question",
        "name": "Which pickup dropdowns does this compatibility code move?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite moves the DPD boxes, Fan Courier CollectPoint and Sameday lockers dropdowns, each only when its shipping method is available."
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

# Compatibility with CurieRO

Fluid Checkout has compatibility code for CurieRO, available since Lite 1.6.1. It shows the pickup point dropdowns below the shipping packages and uses adapted templates for them. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

This page covers the plugin in the folder `curiero-plugin`. There is no admin setting that turns this compatibility on or off.

Pickup dropdowns (Lite): Lite moves the pickup point dropdowns from after the shipping details in the order review to below the shipping packages. This applies to the following dropdowns when their shipping methods are available:

- DPD boxes
- Fan Courier CollectPoint
- Sameday lockers

Dropdown templates (Lite): Lite replaces the shipping plugin's templates for these dropdowns with adapted templates.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 1.6.1 | Included from Lite; no dedicated code |
| Pickup dropdowns | Moves the available pickup dropdowns below the shipping packages | Included from Lite; no dedicated code |
| Dropdown templates | Uses adapted templates for the pickup dropdowns | Included from Lite; no dedicated code |

## Recommended settings

No setting turns this compatibility on or off.

Before going live, check on a staging site that each pickup dropdown your site uses appears below the shipping packages at checkout, and select a pickup point.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with CurieRO included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for CurieRO since Lite 1.6.1. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for CurieRO.

### Where do the pickup dropdowns appear at checkout?

Lite shows them below the shipping packages.

### Which pickup dropdowns does this compatibility code move?

Lite moves the DPD boxes, Fan Courier CollectPoint and Sameday lockers dropdowns, each only when its shipping method is available.

### Do I need to turn on compatibility with this plugin?

No. There is no admin setting that turns this compatibility on or off.
