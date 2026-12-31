---
title: "EU/UK VAT for WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for EU/UK VAT for WooCommerce by WPFactory. See how Lite validates VAT numbers and restores messages after updates."
sidebar_label: "EU/UK VAT for WooCommerce"
slug: /plugins/eu-uk-vat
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
        "name": "Is compatibility with EU/UK VAT for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Compatibility with EU/UK VAT for WooCommerce has been included in Fluid Checkout Lite since Lite 2.5.2. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for EU/UK VAT for WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off. WPFactory's EU/UK VAT for WooCommerce also has its own compatibility setting, which Lite treats as on during checkout unless an earlier customization has already set a value."
        }
      },
      {
        "@type": "Question",
        "name": "Why does WPFactory's EU/UK VAT for WooCommerce show its compatibility setting as off?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The option \"Enable\", under \"Compatibility\" > \"Fluid Checkout for WooCommerce\" in the VAT plugin, is off by default. On the checkout page and during checkout updates, Lite treats it as on, even if you saved it as off, unless an earlier customization has already set a value. Your saved setting stays unchanged."
        }
      },
      {
        "@type": "Question",
        "name": "When is the VAT number validated?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "According to the options in WPFactory's EU/UK VAT for WooCommerce, the VAT number is validated when the page loads, after the customer enters a VAT number and after the customer changes the country. VAT validation in the VAT plugin is on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_eu-vat-for-woocommerce controls it and is enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Is there other compatibility code for VAT plugins?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "This page covers EU/UK VAT for WooCommerce by WPFactory. Lite has separate compatibility code for WooCommerce EU Vat & B2B, and PRO has its own EU-VAT Assistant feature."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with EU/UK VAT for WooCommerce

Fluid Checkout has compatibility code for EU/UK VAT for WooCommerce by WPFactory, available since Lite 2.5.2. It restores VAT validation messages after checkout updates. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for EU/UK VAT for WooCommerce.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

VAT script (Lite): Lite loads its own copy of the frontend script from WPFactory's EU/UK VAT for WooCommerce in place of the original. The VAT plugin controls whether this script is loaded.

Validation (Lite): the script validates the VAT number according to the VAT plugin's options. Validation takes place:

- When the page loads
- After the customer enters a VAT number
- After the customer changes the country

After validation, the script updates the checkout.

Checkout updates (Lite): when the VAT plugin's compatibility with this checkout is on, Lite does the following:

- Saves the VAT progress message and field classes before replacing parts of the checkout
- Restores the progress message and field classes after the update
- Attaches the validation handlers to the VAT field again

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with the VAT number field from WPFactory's EU/UK VAT for WooCommerce.](./img/checkout-vat-number.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| VAT script, validation and checkout updates | Yes | Same, PRO includes all Lite features |
| Additional compatibility code | Not applicable | PRO includes the Lite compatibility code but has no dedicated compatibility code for this plugin |

## Recommended settings

No setting in WP Admin > Fluid Checkout > Settings is specific to this compatibility. The compatibility code loads automatically.

WPFactory's EU/UK VAT for WooCommerce has this setting:

| Settings section | Setting | Default |
|---|---|---|
| WPFactory's EU/UK VAT for WooCommerce > "Compatibility" > "Fluid Checkout for WooCommerce" | "Enable" | Off |

On the checkout page and during checkout updates, Lite treats this setting as on, unless an earlier customization has already set a value. This also applies when you saved the setting as off. Lite does not change the saved setting.

The VAT plugin also controls these features:

| Feature | Default |
|---|---|
| VAT validation | On, and the VAT plugin does not load the script when this is off |
| Progress text | On |
| VAT details | Off |
| Showing or hiding the VAT field by billing company | Off |

![VAT plugin compatibility settings showing the "Fluid Checkout for WooCommerce" option.](./img/vat-compatibility-settings.webp)

Before going live: on a staging site, enter a valid and an invalid VAT number at checkout. Change the country and check the VAT progress message after the checkout updates. Place a test order with a valid VAT number and one without a VAT number, and check the VAT and saved VAT number on each order. If the VAT plugin shows or hides the VAT field by billing company, try both with and without a company name.

## Known issues

- VAT details: the script creates the area for VAT details only when the page first loads. It does not create this area again after a checkout update replaces that part of the page. If you show VAT details, check them after a checkout update on a staging site before going live.
- VAT validation: if VAT validation is turned off in WPFactory's EU/UK VAT for WooCommerce, the VAT plugin does not load the script. VAT validation is on by default. Check your VAT plugin settings and the checkout on a staging site before going live.
- VAT field: the script looks for the VAT plugin's standard VAT number field with the ID `billing_eu_vat_number`. If you customized the checkout fields, check VAT validation on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `eu-vat-for-woocommerce`. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with EU/UK VAT for WooCommerce included in Fluid Checkout Lite or PRO?

Compatibility with EU/UK VAT for WooCommerce has been included in Fluid Checkout Lite since Lite 2.5.2. Fluid Checkout PRO includes this compatibility code but has no dedicated compatibility code for EU/UK VAT for WooCommerce.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off. WPFactory's EU/UK VAT for WooCommerce also has its own compatibility setting, which Lite treats as on during checkout unless an earlier customization has already set a value.

### Why does WPFactory's EU/UK VAT for WooCommerce show its compatibility setting as off?

The option "Enable", under "Compatibility" > "Fluid Checkout for WooCommerce" in the VAT plugin, is off by default. On the checkout page and during checkout updates, Lite treats it as on, even if you saved it as off, unless an earlier customization has already set a value. Your saved setting stays unchanged.

### When is the VAT number validated?

According to the options in WPFactory's EU/UK VAT for WooCommerce, the VAT number is validated when the page loads, after the customer enters a VAT number and after the customer changes the country. VAT validation in the VAT plugin is on by default.

### Can a developer turn off the compatibility code for this plugin?

Yes. The developer filter fc_enable_compat_plugin_eu-vat-for-woocommerce controls it and is enabled by default.

### Is there other compatibility code for VAT plugins?

This page covers EU/UK VAT for WooCommerce by WPFactory. Lite has separate compatibility code for WooCommerce EU Vat & B2B, and PRO has its own EU-VAT Assistant feature.
