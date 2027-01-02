---
title: "Hezarfen for WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Hezarfen for WooCommerce. See how it adapts the checkout address fields, checkout scripts and invoice fields."
sidebar_label: "Hezarfen for WooCommerce"
slug: /plugins/hezarfen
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
        "name": "Is Hezarfen for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.2.1. Fluid Checkout PRO includes the same compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "Does Hezarfen affect how checkout fields appear?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. In version 5.1.1, while Hezarfen is active, Lite does not apply its usual adjustments to checkout fields, such as the email description, autocomplete and showing the email field first. PRO includes this Lite compatibility code, so the same change happens in PRO."
        }
      },
      {
        "@type": "Question",
        "name": "Which countries use the adapted address field layout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turkey. Lite applies the adapted layout to the billing address when the billing country is Turkey, and to the shipping address when the shipping country is Turkey."
        }
      },
      {
        "@type": "Question",
        "name": "How does the compatibility code handle personal invoices?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When Hezarfen's \"Show hezarfen checkout tax fields?\" is on, Lite skips validation of the company, tax number and tax office for personal invoices or when the invoice type is empty. For personal invoices, it also removes company tax values from the billing review text. This Hezarfen setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_hezarfen-for-woocommerce controls this compatibility code and is enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Hezarfen for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Hezarfen is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Hezarfen for WooCommerce

Fluid Checkout has compatibility code for Hezarfen for WooCommerce, available since Lite 2.2.1. Fluid Checkout adapts the Hezarfen checkout fields and scripts, and follows Hezarfen's settings for field order and postcode. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout fields on a staging site before going live with Hezarfen active. Use the client's Hezarfen settings, and place test orders with a personal invoice and a company invoice if the client uses Hezarfen's tax fields.

## Compatibility with Hezarfen for WooCommerce

The compatibility code loads automatically when Hezarfen is active. The plugin folder must keep its original name, `hezarfen-for-woocommerce`. On WordPress.org, the plugin is listed as "Kargo Takip, Kargo SMS, İlçe Mahalle Sözleşme by Hezarfen".

- Address field layout for Turkey: Lite makes the state, city, address 1 and address 2 fields full width and the postcode field half width. Lite applies this layout to the billing address when the billing country is Turkey, and to the shipping address when the shipping country is Turkey.
- Address field order: when Hezarfen's "Auto sort fields in checkout form?" is on, Lite sets the order of those address fields for Turkey to state, city, address 1, address 2 and postcode.
- Hidden postcode: when Hezarfen's "Hide postcode fields?" is on, Lite hides the postcode field for Turkey and makes it optional.
- Checkout script: Lite loads its adapted version of the Hezarfen checkout script. The script starts again after checkout updates and handles the neighborhood field selection.
- Invoice type and tax fields: when Hezarfen's "Show hezarfen checkout tax fields?" is on, Lite does not copy the shipping company to the billing company when both addresses are the same.
- Personal invoices: with the same Hezarfen setting on, Lite skips validation of the company, tax number and tax office when the invoice type is personal or empty. For personal invoices, Lite removes company tax values from the billing review text.

Hezarfen's "Auto sort fields in checkout form?", "Hide postcode fields?" and "Show hezarfen checkout tax fields?" settings are off by default.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Hezarfen for WooCommerce | Yes, since 2.2.1 | Included from Lite; no dedicated code |
| Address field layout for Turkey | Yes | Included from Lite |
| Adapted Hezarfen checkout script | Yes | Included from Lite |
| Invoice type and tax fields | Yes, when Hezarfen tax fields are enabled; this setting is off by default | Included from Lite |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Hezarfen is active.

Hezarfen settings are in WooCommerce > Settings > Hezarfen:

- "Auto sort fields in checkout form?": off by default.
- "Hide postcode fields?": off by default.
- "Show hezarfen checkout tax fields?": off by default.

## Known issues

- Checkout field display: in version 5.1.1, while Hezarfen is active, Lite does not apply its usual adjustments to checkout fields, such as the email description, autocomplete and showing the email field first. PRO includes this Lite compatibility code, so the same change happens in PRO. Check the checkout fields on a staging site before going live.
- Field icons and descriptions after switching to Turkey: in version 5.1.1, after the country is switched to Turkey, the validation check icon can overlap the dropdown arrow on Hezarfen's select fields, and the "House number and street name" description can stay under the Neighborhood field until the checkout fields refresh. Before going live, check the Turkish address fields on a staging site.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Hezarfen for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.2.1. Fluid Checkout PRO includes the same compatibility code.

### Does Hezarfen affect how checkout fields appear?

Yes. In version 5.1.1, while Hezarfen is active, Lite does not apply its usual adjustments to checkout fields, such as the email description, autocomplete and showing the email field first. PRO includes this Lite compatibility code, so the same change happens in PRO.

### Which countries use the adapted address field layout?

Turkey. Lite applies the adapted layout to the billing address when the billing country is Turkey, and to the shipping address when the shipping country is Turkey.

### How does the compatibility code handle personal invoices?

When Hezarfen's "Show hezarfen checkout tax fields?" is on, Lite skips validation of the company, tax number and tax office for personal invoices or when the invoice type is empty. For personal invoices, it also removes company tax values from the billing review text. This Hezarfen setting is off by default.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_enable_compat_plugin_hezarfen-for-woocommerce controls this compatibility code and is enabled by default.

### Do I need to turn on the Hezarfen for WooCommerce compatibility code?

No. It loads automatically when Hezarfen is active.
