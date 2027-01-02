---
title: "AutomateWoo (Birthdays Add-on) and Fluid Checkout"
description: "Fluid Checkout has compatibility code for AutomateWoo (Birthdays Add-on) by WooCommerce. See where the birthday field appears and how it is styled."
sidebar_label: "AutomateWoo Birthdays"
slug: /plugins/automatewoo-birthdays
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
        "name": "Is AutomateWoo (Birthdays Add-on) compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.2.0. Fluid Checkout PRO includes the same compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the birthday field appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With the default add-on setting, the birthday field appears after the order notes. The add-on setting \"Checkout field placement\" also offers \"Before order notes\" and \"After billing details\"."
        }
      },
      {
        "@type": "Question",
        "name": "When does the compatibility code change the birthday field placement?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Only when \"Checkout field placement\" is \"After billing details\". With the other options, the field stays where the add-on places it."
        }
      },
      {
        "@type": "Question",
        "name": "What else does the compatibility code change?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It adds checkout styles for the birthday fields and the create account area, in both Lite and PRO."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the AutomateWoo (Birthdays Add-on) compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when AutomateWoo (Birthdays Add-on) is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with AutomateWoo (Birthdays Add-on)

Fluid Checkout has compatibility code for AutomateWoo (Birthdays Add-on) by WooCommerce, available since Lite 4.2.0. Fluid Checkout places the birthday field after the billing fields when the add-on is set to show it after the billing details, and adds styles for the birthday fields. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the birthday field at checkout on a staging site before going live, using the placement chosen for your site. Check this with the client site's AutomateWoo settings, and check the create account area at the same time.

## Compatibility with AutomateWoo (Birthdays Add-on)

The compatibility code loads automatically when AutomateWoo (Birthdays Add-on) is active. The plugin folder must keep its original name, `automatewoo-birthdays`.

- Birthday field after billing details: when the add-on setting "Checkout field placement" is "After billing details", Lite places the birthday field after the billing fields at checkout.
- Other placements: when "Checkout field placement" is "After order notes" or "Before order notes", Lite leaves the birthday field where the add-on places it. The default is "After order notes".
- Styles: Lite adds checkout styles for the birthday fields and the create account area.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for AutomateWoo (Birthdays Add-on) | Yes, since 4.2.0 | Included from Lite; no dedicated code |
| Birthday field after billing details | Places the field after the billing fields when "Checkout field placement" is "After billing details" | Included from Lite |
| Other birthday field placements | Left as the add-on sets them; the default is "After order notes" | Included from Lite |
| Birthday field and create account styles | Yes | Included from Lite |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when AutomateWoo (Birthdays Add-on) is active.

AutomateWoo (Birthdays Add-on) setting:

- "Checkout field placement": "After order notes" by default. The other options are "Before order notes" and "After billing details". The add-on states that this setting has no effect with Checkout Blocks.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is AutomateWoo (Birthdays Add-on) compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.2.0. Fluid Checkout PRO includes the same compatibility code.

### Where does the birthday field appear at checkout?

With the default add-on setting, the birthday field appears after the order notes. The add-on setting "Checkout field placement" also offers "Before order notes" and "After billing details".

### When does the compatibility code change the birthday field placement?

Only when "Checkout field placement" is "After billing details". With the other options, the field stays where the add-on places it.

### What else does the compatibility code change?

It adds checkout styles for the birthday fields and the create account area, in both Lite and PRO.

### Do I need to turn on the AutomateWoo (Birthdays Add-on) compatibility code?

No. It loads automatically when AutomateWoo (Birthdays Add-on) is active.
