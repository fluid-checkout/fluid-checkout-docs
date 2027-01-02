---
title: "SuperFaktura WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for SuperFaktura WooCommerce. See how Lite and PRO show company fields and make them required for business clients."
sidebar_label: "SuperFaktura WooCommerce"
slug: /plugins/superfaktura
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
        "name": "Is compatibility with SuperFaktura WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for SuperFaktura WooCommerce since Lite 3.1.11. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for SuperFaktura WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder."
        }
      },
      {
        "@type": "Question",
        "name": "When are the company fields required?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the customer checks \"Buy as Business client\" and SuperFaktura's corresponding option for that field is set to required. The options for \"ID #\", \"VAT #\" and \"TAX ID #\" are optional by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are the company fields hidden with the other optional fields?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite does not put the company fields behind the link for optional fields. The adapted checkout script shows or hides the company fields."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with SuperFaktura WooCommerce

Fluid Checkout has compatibility code for SuperFaktura WooCommerce, available since Lite 3.1.11. It does not put the company fields behind the link for optional fields, and it makes some of them required for business clients when SuperFaktura requires them. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `woocommerce-superfaktura`.

Company fields (Lite): Lite does not put the following fields behind the link for optional fields:

- Company
- ID #
- VAT #
- TAX ID #

Required fields for business clients (Lite): when the customer checks "Buy as Business client", Lite makes each of the following fields required if SuperFaktura's corresponding option is set to required:

- ID #
- VAT #
- TAX ID #

These three options are optional by default.

Billing step (Lite): when "Buy as Business client" is not checked, Lite leaves the following fields out of the check that determines whether the billing step is complete:

- ID #
- VAT #
- TAX ID #

Checkout updates (Lite): Lite uses an adapted copy of the SuperFaktura checkout script. This adapted script shows or hides the company fields, and it updates the checkout when the customer changes "Buy as Business client" or "VAT #", so that reverse-charge VAT is reflected.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 3.1.11 | Same, PRO includes all Lite features and has no dedicated code |
| Company fields | Does not put company, "ID #", "VAT #" and "TAX ID #" behind the link for optional fields | Same, PRO includes all Lite features |
| Required company fields | Makes the fields required for business clients when SuperFaktura requires them | Same, PRO includes all Lite features |
| Billing step and checkout updates | Adapts the billing step check and uses an adapted checkout script | Same, PRO includes all Lite features |

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

SuperFaktura has its own options for the following fields. Setting an option to required makes that field required for business clients when the customer checks "Buy as Business client":

| Field | Default |
|---|---|
| "ID #" | Optional |
| "VAT #" | Optional |
| "TAX ID #" | Optional |

Before going live, check the following on a staging site:

- Billing step with "Buy as Business client" checked
- Billing step with "Buy as Business client" unchecked
- Checkout update after changing "VAT #"

## Known issues

- Company name for business clients: in version 5.1.1, in Lite and PRO, when "Add company billing fields to checkout" is on (the default), checking "Buy as Business client" shows the ID #, TAX ID # and VAT # fields but keeps the Company name field hidden. If Company name is set as required, customers are asked to fill in a field they can't see. Before going live, check the business client fields on a staging site.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with SuperFaktura WooCommerce included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for SuperFaktura WooCommerce since Lite 3.1.11. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for SuperFaktura WooCommerce.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder.

### When are the company fields required?

When the customer checks "Buy as Business client" and SuperFaktura's corresponding option for that field is set to required. The options for "ID #", "VAT #" and "TAX ID #" are optional by default.

### Are the company fields hidden with the other optional fields?

No. Lite does not put the company fields behind the link for optional fields. The adapted checkout script shows or hides the company fields.
