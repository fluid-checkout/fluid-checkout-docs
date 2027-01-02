---
title: "WC City Select Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WC City Select. See how Lite and PRO use an adapted city selection script on the cart, checkout and address pages."
sidebar_label: "WC City Select"
slug: /plugins/wc-city-select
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
        "name": "Is compatibility with WC City Select included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for WC City Select since Lite 4.1.5. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for WC City Select."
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
        "name": "On which pages does WC City Select load its script?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the cart page, the checkout page and the edit address page."
        }
      },
      {
        "@type": "Question",
        "name": "Does Lite use WC City Select's own script?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite uses its adapted city selection script instead of WC City Select's own script."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WC City Select

Fluid Checkout has compatibility code for WC City Select, available since Lite 4.1.5. It uses an adapted city selection script instead of WC City Select's own script. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `wc-city-select`.

City selection script (Lite): Lite registers its own adapted city selection script before WC City Select loads its script, and the adapted script is used instead. It is the same script Lite uses for a different plugin, States, Cities, and Places for WooCommerce.

Pages with the city selection script (Lite): WC City Select loads its script on the following pages:

- Cart page
- Checkout page
- Edit address page

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 4.1.5 | Same, PRO includes all Lite features and has no dedicated code |
| City selection script | Uses an adapted city selection script instead of WC City Select's script | Same, PRO includes all Lite features |

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

Before going live: on a staging site, check the city dropdown on the cart page, the checkout page and the edit address page.

## Known issues

- Validation icon on the city dropdown: in version 5.1.1, after a valid city is picked, the validation check icon can overlap the dropdown arrow on the city field. Before going live, check the city field on a staging site.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with WC City Select included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for WC City Select since Lite 4.1.5. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for WC City Select.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder.

### On which pages does WC City Select load its script?

On the cart page, the checkout page and the edit address page.

### Does Lite use WC City Select's own script?

No. Lite uses its adapted city selection script instead of WC City Select's own script.
