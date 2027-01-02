---
title: "BRT Fermopoint Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for BRT Fermopoint. See how Lite and PRO show pickup points at checkout, require a selection and save the chosen point."
sidebar_label: "BRT Fermopoint"
slug: /plugins/brt-fermopoint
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
        "name": "Is compatibility with BRT Fermopoint included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for BRT Fermopoint since Lite 3.0.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BRT Fermopoint since PRO 3.1.2."
        }
      },
      {
        "@type": "Question",
        "name": "Can customers continue without selecting a pickup point?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. When this shipping method is selected and no pickup point is selected, the shipping step remains incomplete."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO support local pickup with this shipping method?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when PRO \"Local pickup\" is enabled. PRO \"Local pickup\" is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Why do the shipping method description and the pickup point description run together?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "In version 5.1.1, in Lite and PRO, when the shipping method already has a description, the line break before the pickup point description is missing. This happens at checkout, and on the PRO cart page when \"Enable cart page optimizations\" is on."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with BRT Fermopoint

Fluid Checkout has compatibility code for BRT Fermopoint by BRT, available since Lite 3.0.0. It shows the pickup point selection below the shipping packages and requires a pickup point before continuing. Fluid Checkout PRO adds its own compatibility code, available since PRO 3.1.2.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

This page covers BRT Fermopoint in the folder `wc-brt-fermopoint-shipping-methods`. The compatibility changes require the core components of BRT Fermopoint.

Pickup selection (Lite): Lite moves the map or list of pickup points below the shipping packages and replaces BRT Fermopoint's script. 
Validation (Lite): Lite saves the selected pickup point in the session and validates it. When no pickup point is selected, the shipping step remains incomplete. The validation message is "Selecting a collection point is required when shipping with FermoPoint."

Review text (Lite): Lite adds the pickup point address to the shipping method review text when pickup review text is enabled. This is enabled by default.

Description and refresh button (Lite): Lite moves the refresh button to the shipping method label and adds BRT Fermopoint's description without the refresh image.

This page covers BRT Fermopoint only. Fermo!Point Woocommerce is a different plugin.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 3.0.0 | Included from Lite; additional PRO code since 3.1.2 |
| Pickup selection and validation | Moves the map or list below the shipping packages, saves the selection and requires a pickup point | Same, PRO includes all Lite features |
| Review text | Adds the pickup point address to the shipping method review text by default | Same, PRO includes all Lite features |
| Description and refresh button | Moves the refresh button and adds BRT Fermopoint's description | Same at checkout. PRO also uses the same description handling on the cart when "Enable cart page optimizations" is on |
| Local pickup | No dedicated code | Treats this shipping method as local pickup when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default. |
| Styles | Checkout styles | Checkout styles from Lite and additional pickup point styles |

## Local pickup and cart page in PRO

When PRO "Local pickup" is enabled, PRO treats this shipping method as local pickup and supplies the pickup point address. When this shipping method is selected and PRO "Local pickup" is enabled, PRO also adds optional shipping city and postcode search fields. PRO "Local pickup" is off by default.

On the cart page, PRO uses the same description handling for this shipping method when "Enable cart page optimizations" is on.

## Recommended settings

The pickup point address appears in the shipping method review text by default.

On the PRO cart page, the description handling requires "Enable cart page optimizations". PRO "Local pickup" is off by default.

Before going live, check the following on a staging site:

- The pickup point map or list below the shipping packages
- The validation message without selecting a pickup point
- The shipping method description after selecting a pickup point
- With PRO, if your site uses PRO "Local pickup", the pickup address and the city and postcode search fields. PRO "Local pickup" is off by default.

## Known issues

- Shipping method descriptions: in version 5.1.1, in Lite and PRO, when the shipping method already has a description, the line break before the pickup point description is missing, so the two descriptions run together. PHP also reports a warning. This happens at checkout in both Lite and PRO, and on the PRO cart page when "Enable cart page optimizations" is on. When "Enable cart page optimizations" is off, the PRO cart page is not affected. Before going live, check the shipping method descriptions on a staging site.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with BRT Fermopoint included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for BRT Fermopoint since Lite 3.0.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BRT Fermopoint since PRO 3.1.2.

### Can customers continue without selecting a pickup point?

No. When this shipping method is selected and no pickup point is selected, the shipping step remains incomplete.

### Does PRO support local pickup with this shipping method?

Yes, when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default.

### Why do the shipping method description and the pickup point description run together?

In version 5.1.1, in Lite and PRO, when the shipping method already has a description, the line break before the pickup point description is missing. This happens at checkout, and on the PRO cart page when "Enable cart page optimizations" is on.
