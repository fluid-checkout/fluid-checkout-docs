---
title: "YITH WooCommerce Checkout Manager and Fluid Checkout"
description: "Fluid Checkout has compatibility code for YITH WooCommerce Checkout Manager. See how custom checkout fields appear in the checkout and its summaries."
sidebar_label: "YITH WooCommerce Checkout Manager"
slug: /plugins/yith-checkout-manager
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
        "name": "What does the compatibility code do for YITH WooCommerce Checkout Manager?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It adapts YITH custom fields and changes where they appear in the checkout summaries. PRO also changes the custom fields displayed for Address book entries and keeps the description of the EU VAT field."
        }
      },
      {
        "@type": "Question",
        "name": "Is YITH WooCommerce Checkout Manager compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.0.6. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 5.0.0."
        }
      },
      {
        "@type": "Question",
        "name": "Where do YITH custom fields appear in the checkout summary?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Filled-in YITH custom fields from the \"additional\" section appear after the order notes in the order notes summary. YITH custom fields from the billing and shipping sections are removed from the address summaries."
        }
      },
      {
        "@type": "Question",
        "name": "Are YITH optional and conditional fields hidden behind a link?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "YITH heading fields and conditionally required fields stay visible instead of being placed behind the optional-fields link."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code validate VAT numbers from YITH WooCommerce Checkout Manager?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when YITH's \"Enable VAT JS Validation (EU)\" option is on. This option is off by default. For an invalid VAT number, the checkout shows \"The VAT number you have entered seems to be wrong.\""
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the YITH WooCommerce Checkout Manager compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when YITH WooCommerce Checkout Manager is active."
        }
      },
      {
        "@type": "Question",
        "name": "Which countries does YITH's VAT validation option cover?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "YITH describes its \"Enable VAT JS Validation (EU)\" option as available only for European countries. YITH also says the \"Country\" field is required for this option. The option is off by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with YITH WooCommerce Checkout Manager

Fluid Checkout has compatibility code for YITH WooCommerce Checkout Manager, available since Lite 4.0.6. Fluid Checkout adapts YITH custom fields and their display in the checkout summaries. Fluid Checkout PRO adds its own compatibility code since PRO 5.0.0.

We recommend that you check your YITH custom fields at checkout on a staging site before going live. Test each type of field your site uses, including required and conditional fields, switch the billing and shipping country, place a test order, and check the saved field values on the order.

## Compatibility with YITH WooCommerce Checkout Manager

The compatibility code loads automatically when YITH WooCommerce Checkout Manager is active.

- Required fields: when the checkout updates the address fields for a country, Lite also updates whether each field is required or optional.
- Headings and conditional fields: Lite keeps YITH heading fields and conditionally required fields visible, instead of placing them behind the optional-fields link.
- Address summaries: Lite removes YITH custom billing and shipping fields from the standard extra-field lines of the billing and shipping address summaries.
- Order notes summary: Lite adds the order notes to this summary, followed by the values of any filled-in YITH custom fields in the "additional" section.
- Checkout updates: Lite uses a modified copy of the YITH script. It leaves field validation to Fluid Checkout, initializes tooltips and date pickers again after checkout updates, and marks conditional fields that are required.
- VAT validation: when YITH's "Enable VAT JS Validation (EU)" option is on, Lite validates the VAT field. For an invalid value, it shows "The VAT number you have entered seems to be wrong."
- Address book: PRO removes YITH custom billing and shipping fields from the data displayed for Address book entries. The PRO Address book is off by default.
- EU VAT field: PRO keeps the description of its billing VAT number field after YITH processes the billing fields, when both have this field.
- Labels: Lite stops radio and checkbox labels inside the checkout from floating.

QuadLayers Checkout Manager is a separate plugin with its own guide: [QuadLayers Checkout Manager compatibility](https://docs.fluidcheckout.com/compatibility/plugins/quadlayers-checkout-manager/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with YITH heading, conditional and required fields.](./img/yith-checkout-manager-fields.webp)

![PRO Address book entry with YITH WooCommerce Checkout Manager active.](./img/yith-checkout-manager-address-book.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for YITH WooCommerce Checkout Manager | Yes, since 4.0.6 | Included from Lite; additional PRO code since 5.0.0 |
| YITH custom fields in Address book entries | No dedicated compatibility code | Removed from displayed data |
| PRO EU VAT field | No dedicated compatibility code | Restores only the field description in version 5.1.1 |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when YITH WooCommerce Checkout Manager is active.

In WP Admin > Fluid Checkout > Settings:

- "Checkout" > "Optional fields" > "Hide optional fields behind a link button": on by default.
- PRO "Address book" > "Address book" > "Enable the address book feature": off by default.
- PRO "EU-VAT Assistant" > "VAT number field" > "Field visibility": controls the PRO VAT number field.

YITH WooCommerce Checkout Manager has the option "Enable VAT JS Validation (EU)" in its general options. It is off by default. YITH describes this option as available only for European countries and says that the "Country" field is also required.

## Known issues

- EU VAT field: in version 5.1.1, PRO restores only the description of the EU VAT field. It does not add the field back if YITH removed it. Check the EU VAT field at checkout on a staging site before going live.
- Custom billing and shipping fields: only YITH custom fields from the "additional" section are added to the order notes summary. YITH custom fields from the billing and shipping sections are removed from the address summaries. Check the checkout summaries on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `yith-woocommerce-checkout-manager`.
- Order notes summary: with YITH WooCommerce Checkout Manager active, the completed Additional notes summary at checkout displays the order note twice. Check the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for YITH WooCommerce Checkout Manager?

It adapts YITH custom fields and changes where they appear in the checkout summaries. PRO also changes the custom fields displayed for Address book entries and keeps the description of the EU VAT field.

### Is YITH WooCommerce Checkout Manager compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.0.6. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 5.0.0.

### Where do YITH custom fields appear in the checkout summary?

Filled-in YITH custom fields from the "additional" section appear after the order notes in the order notes summary. YITH custom fields from the billing and shipping sections are removed from the address summaries.

### Are YITH optional and conditional fields hidden behind a link?

YITH heading fields and conditionally required fields stay visible instead of being placed behind the optional-fields link.

### Does the compatibility code validate VAT numbers from YITH WooCommerce Checkout Manager?

Yes, when YITH's "Enable VAT JS Validation (EU)" option is on. This option is off by default. For an invalid VAT number, the checkout shows "The VAT number you have entered seems to be wrong."

### Do I need to turn on the YITH WooCommerce Checkout Manager compatibility code?

No. It loads automatically when YITH WooCommerce Checkout Manager is active.

### Which countries does YITH's VAT validation option cover?

YITH describes its "Enable VAT JS Validation (EU)" option as available only for European countries. YITH also says the "Country" field is required for this option. The option is off by default.
