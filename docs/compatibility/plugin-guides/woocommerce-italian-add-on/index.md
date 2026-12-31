---
title: "WooCommerce Italian Add-on Plus Compatibility Guide"
description: "Fluid Checkout has compatibility code for WooCommerce Italian Add-on Plus. See how the Italian fiscal fields for e-invoicing behave in the multi-step checkout."
sidebar_label: "Italian Add-on"
slug: /plugins/woocommerce-italian-add-on
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the WooCommerce Italian add-on?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Italian Add-on Plus, added in Lite 4.1.5. It reruns the add-on's field checks after checkout updates, and when the customer type or billing country changes. It also keeps the VAT number, Tax Code and PEC fields visible instead of behind an \"Add ... (optional)\" link."
      }
    },
    {
      "@type": "Question",
      "name": "Is the Italian Add-on compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite, since 4.1.5, for WooCommerce Italian Add-on Plus. Fluid Checkout PRO has no Italian Add-on code of its own, so the compatibility code works the same with PRO."
      }
    },
    {
      "@type": "Question",
      "name": "What does the compatibility code do when the customer type or billing country changes?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the \"Personal or Business\" field changes, the code reruns the add-on's customer type check. When the billing country changes, it reruns the add-on's check for required fields."
      }
    },
    {
      "@type": "Question",
      "name": "Are the Italian fiscal fields hidden behind a link?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No, not with the Italian Add-on Plus. The compatibility code keeps the \"VAT number\", \"Tax Code\" and \"Certified Email Address or Recipient Code\" fields visible instead of behind an \"Add ... (optional)\" link."
      }
    },
    {
      "@type": "Question",
      "name": "Are there any Fluid Checkout settings for the Italian Add-on?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no Fluid Checkout settings specific to the Italian Add-on. The compatibility code applies on its own when the Italian Add-on Plus is active."
      }
    },
    {
      "@type": "Question",
      "name": "Which Italian fiscal fields does the Italian Add-on Plus add?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Depending on its settings, the Italian Add-on Plus adds \"Need Invoice\", \"Personal or Business\", \"VAT number\", \"Tax Code\" and \"Certified Email Address or Recipient Code\". \"Tax Code\" is added only when the add-on setting \"Additional field for the tax code if Italian company\" is not \"No\". \"Certified Email Address or Recipient Code\" is added only when the add-on setting \"Adds the fields for Electronic Invoicing\" is on."
      }
    },
    {
      "@type": "Question",
      "name": "When do the Tax Code and PEC fields show at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The \"Tax Code\" and \"Certified Email Address or Recipient Code\" fields show only for Italy, for a business customer, when the invoice is mandatory, when \"Need Invoice\" is checked, or when the add-on setting \"Tax data are required for Italy\" is \"Yes\". Which fields are shown or required also depends on the Italian Add-on settings."
      }
    },
    {
      "@type": "Question",
      "name": "Where are the Italian Add-on settings?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Italian Add-on settings are at WP Admin > WooCommerce > Italian Add-on. They decide which fiscal fields are added and when they are required."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Italian Add-on Plus

Italian sites need fiscal fields for e-invoicing, such as the Tax Code (Codice Fiscale), the VAT number (Partita IVA), the PEC or recipient code, and the "Need Invoice" choice. Fluid Checkout has compatibility code for WooCommerce Italian Add-on Plus, added in Lite 4.1.5. It reruns the add-on's field checks after checkout updates, and when the customer type or billing country changes. It also keeps the VAT number, Tax Code and PEC fields visible instead of behind an "Add ... (optional)" link. Fluid Checkout PRO adds no Italian Add-on code of its own.

We recommend that you check the Italian fiscal fields on a staging site before going live.

![Checkout with the Italian fiscal fields of the Italian Add-on.](./img/italian-add-on-checkout-fields.webp)

## Compatibility with the Italian Add-on

- Field checks after updates: the compatibility code reruns the Italian Add-on field checks once when the checkout loads, and again after checkout updates.
- Customer type: when the "Personal or Business" field changes, the code reruns the add-on's customer type check.
- Billing country: when the billing country changes, the code reruns the add-on's check for required fields.
- Optional fields: the code keeps the "VAT number", "Tax Code" and "Certified Email Address or Recipient Code" (Indirizzo PEC o Codice Destinatario) fields out of the list of optional fields hidden behind a link. These fields stay visible instead of behind an "Add ... (optional)" link. For hidden optional fields, see  [Hidden optional fields](https://fluidcheckout.com/docs/feature-hidden-optional-fields/) .
- Loading: the compatibility code loads only when the Italian Add-on Plus is active.

The Italian Add-on Plus is listed under tax and EU checkout on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

## Plus edition and free plugin

The compatibility code supports the paid Italian Add-on Plus.

The free "PDF Invoices Italian Add-on for WooCommerce" is not supported yet.

## Italian fiscal fields in the Italian Add-on Plus

The Italian Add-on Plus adds these fields, depending on its settings:

- "Need Invoice": a checkbox, shown when the invoice is optional in the add-on settings.
- "Personal or Business": a select field with the options "Personal" and "Business".
- "VAT number": a text field.
- "Tax Code": a text field, added only when the add-on setting "Additional field for the tax code if Italian company" is not "No".
- "Certified Email Address or Recipient Code": a text field, added only when the add-on setting "Adds the fields for Electronic Invoicing" is on.

When the fields are required, according to the Italian Add-on Plus rules:

- "VAT number": required for business customers, or for personal customers in the site's default country, when the invoice is mandatory, when "Need Invoice" is checked, or when the add-on setting "Tax data are required for Italy" is "Yes". For personal customers, the add-on changes this field's label to "Tax Code".
- "Tax Code": required when it is shown and "Additional field for the tax code if Italian company" is "Add a mandatory tax code field". It shows only for Italy, for a business customer, when the invoice is mandatory, when "Need Invoice" is checked, or when the add-on setting "Tax data are required for Italy" is "Yes".
- "Certified Email Address or Recipient Code": required when it is shown.

The add-on setting "Hide the Italian Add-on fields if billing country is outside EU?" can hide the Italian Add-on fields when the billing country is outside the EU, or when it is not the site's default country, depending on the option chosen. When the invoice is optional, it hides the "Need Invoice" checkbox. When the invoice is mandatory, or "Tax data are required for Italy" is "Yes", it hides the "Personal or Business", "VAT number", "Tax Code" and "Certified Email Address or Recipient Code" fields.

Which fields are shown or required depends on the customer type, the billing country and whether an invoice is requested. For example, the "Tax Code" and "Certified Email Address or Recipient Code" fields show only for Italy, for a business customer, when the invoice is mandatory, when "Need Invoice" is checked, or when the add-on setting "Tax data are required for Italy" is "Yes".

![The "Personal or Business" customer type field of the Italian Add-on.](./img/italian-add-on-customer-type-field.webp)

![Italian fiscal fields for a business customer and for a personal customer.](./img/italian-add-on-company-vs-private.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for the Italian Add-on Plus | Yes, since 4.1.5 | Same, from Lite code |
| Italian Add-on code in PRO | Not applicable | None |

## Recommended settings

There are no Fluid Checkout settings specific to the Italian Add-on. The compatibility code applies on its own when the Italian Add-on Plus is active.

The Italian Add-on settings are at WP Admin > WooCommerce > Italian Add-on. They decide which fiscal fields are added and when they are required.

## Setup checks on a staging site

Before going live, check the setup on a staging site:

1. Check the add-on settings at WP Admin > WooCommerce > Italian Add-on, including whether the invoice is optional or mandatory, the electronic invoicing fields, and the additional tax code field.
2. Place orders as a personal customer and as a business customer, with an Italian billing address and with a non-Italian billing address.
3. Switch "Personal or Business" and the billing country, and trigger a checkout update, for example by changing the shipping method.
4. Check that the "VAT number", "Tax Code" and "Certified Email Address or Recipient Code" fields are not behind an "Add ... (optional)" link.
5. If you change the add-on "VAT/Tax Code field position" or the billing address position, check where the Italian fields appear.

Handover tip: tell the client which add-on settings control the fiscal fields, and that Fluid Checkout has no settings of its own for the add-on.

## Known issues

- Field positions: if you change the add-on field position or the billing address position, check where the Italian fields appear on a staging site before going live.

Related pages: [PDF Invoices and Packing Slips compatibility](https://docs.fluidcheckout.com/compatibility/plugins/woocommerce-pdf-invoices-packing-slips/) and [German Market compatibility](https://docs.fluidcheckout.com/compatibility/plugins/german-market/).

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with the WooCommerce Italian add-on?

Fluid Checkout has compatibility code for the Italian Add-on Plus, added in Lite 4.1.5. It reruns the add-on's field checks after checkout updates, and when the customer type or billing country changes. It also keeps the VAT number, Tax Code and PEC fields visible instead of behind an "Add ... (optional)" link.

### Is the Italian Add-on compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite, since 4.1.5, for WooCommerce Italian Add-on Plus. Fluid Checkout PRO has no Italian Add-on code of its own, so the compatibility code works the same with PRO.

### What does the compatibility code do when the customer type or billing country changes?

When the "Personal or Business" field changes, the code reruns the add-on's customer type check. When the billing country changes, it reruns the add-on's check for required fields.

### Are the Italian fiscal fields hidden behind a link?

No, not with the Italian Add-on Plus. The compatibility code keeps the "VAT number", "Tax Code" and "Certified Email Address or Recipient Code" fields visible instead of behind an "Add ... (optional)" link.

### Are there any Fluid Checkout settings for the Italian Add-on?

No. There are no Fluid Checkout settings specific to the Italian Add-on. The compatibility code applies on its own when the Italian Add-on Plus is active.

### Which Italian fiscal fields does the Italian Add-on Plus add?

Depending on its settings, the Italian Add-on Plus adds "Need Invoice", "Personal or Business", "VAT number", "Tax Code" and "Certified Email Address or Recipient Code". "Tax Code" is added only when the add-on setting "Additional field for the tax code if Italian company" is not "No". "Certified Email Address or Recipient Code" is added only when the add-on setting "Adds the fields for Electronic Invoicing" is on.

### When do the Tax Code and PEC fields show at checkout?

The "Tax Code" and "Certified Email Address or Recipient Code" fields show only for Italy, for a business customer, when the invoice is mandatory, when "Need Invoice" is checked, or when the add-on setting "Tax data are required for Italy" is "Yes". Which fields are shown or required also depends on the Italian Add-on settings.

### Where are the Italian Add-on settings?

The Italian Add-on settings are at WP Admin > WooCommerce > Italian Add-on. They decide which fiscal fields are added and when they are required.
