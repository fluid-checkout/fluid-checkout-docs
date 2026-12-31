---
title: "Colissimo shipping methods and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Colissimo shipping methods for WooCommerce. See how PRO handles Colissimo relay pickup points."
sidebar_label: "Colissimo"
slug: /plugins/colissimo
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
        "name": "What does the compatibility code do for Colissimo shipping methods for WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It removes the Colissimo pickup widget outside checkout and adds the button style to the pickup map button at checkout. When PRO's \"Local pickup\" setting is enabled, PRO also treats Colissimo relay methods as local pickup."
        }
      },
      {
        "@type": "Question",
        "name": "Is Colissimo shipping methods for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.5.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.2."
        }
      },
      {
        "@type": "Question",
        "name": "Does the Colissimo pickup widget appear outside checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code removes the Colissimo pickup widget from the shipping methods everywhere except the checkout."
        }
      },
      {
        "@type": "Question",
        "name": "Can PRO request the nearest Colissimo pickup point automatically?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when PRO's \"Local pickup\" setting is enabled. This setting is off by default. In Colissimo, enable \"Select automatically the nearest relay point\" under \"Colissimo relay\". If no pickup point is selected, PRO requests the default pickup point when the customer's shipping address, postcode, city and country are filled in."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO show Colissimo order statuses in the order status bar?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO leaves Colissimo's own order statuses out of the PRO order status bar."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Colissimo shipping methods for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Colissimo shipping methods for WooCommerce is active."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO's Local pickup setting do?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO has its own \"Local pickup\" setting, which is separate from Colissimo shipping methods for WooCommerce and is off by default. When this setting is enabled, PRO removes the shipping address section when a local pickup shipping method is selected. It also makes PRO treat Colissimo relay methods as local pickup and use the selected or default Colissimo pickup point address."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Colissimo shipping methods for WooCommerce

Fluid Checkout has compatibility code for Colissimo shipping methods for WooCommerce, available since Lite 2.5.0. Fluid Checkout shows the Colissimo pickup widget at checkout and removes it from other pages. Fluid Checkout PRO adds its own compatibility code since PRO 2.1.2 and treats Colissimo relay methods as pickup when PRO's "Local pickup" setting is enabled. This setting is off by default.

We recommend that you check a Colissimo relay shipping method on a staging site before going live.

## Compatibility with Colissimo shipping methods for WooCommerce

The compatibility code loads automatically when Colissimo shipping methods for WooCommerce is active.

- Pickup widget outside checkout: Lite removes the Colissimo pickup widget from the shipping methods on every page except the checkout.
- Pickup map button: at checkout, Lite adds the button style to the Colissimo pickup map button for the Colissimo relay method. Lite also adjusts the sizing of the Colissimo pickup widget at checkout.
- Google Address Autocomplete: when the separate Google Address Autocomplete plugin is active, enabled and has an API key, Lite uses that plugin's version of the pickup map.
- PRO Google address autocomplete: when PRO's own Google address autocomplete is enabled, PRO removes Colissimo's Google Maps script from the map output of older Colissimo versions.
- Pickup methods and addresses: when PRO's "Local pickup" setting is enabled, PRO treats Colissimo relay methods as local pickup and uses the selected or default Colissimo pickup point address. This setting is off by default.
- Shipping address and summary: with older Colissimo versions, PRO marks the shipping address section as incomplete when any selected package uses a Colissimo relay method and no pickup point is found. It adds the pickup point name, distance and address to the shipping method summary, or shows "Pickup point not selected yet."
- Order status bar: PRO leaves Colissimo's own order statuses out of the PRO order status bar.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Colissimo shipping methods for WooCommerce | Yes, since 2.5.0 | Included from Lite; additional PRO code since 2.1.2 |
| Colissimo relay methods treated as local pickup | No | Yes, when PRO's "Local pickup" setting is enabled |
| Colissimo order statuses left out of the PRO order status bar | No | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Colissimo shipping methods for WooCommerce is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Local pickup" > "Local pickup": removes the shipping address section when a local pickup shipping method is selected. Enable it for PRO to treat Colissimo relay methods as local pickup and use the selected or default Colissimo pickup point address. Off by default.
- PRO "Address autocomplete" > "Google address autocomplete" > "Enable Google address autocomplete", with the setting "Google API key".

Colissimo has the setting "Colissimo relay" > "Select automatically the nearest relay point". When this setting and PRO's "Local pickup" setting are enabled and no pickup point is selected, PRO requests the default pickup point if the customer's shipping address, postcode, city and country are filled in.

## Known issues

- Colissimo versions: the changes to shipping address completion and the pickup point summary depend on older Colissimo versions. Check the pickup point selection and the shipping summary on a staging site before going live. Check the PRO shipping summary with the Colissimo version installed on your site, and check what the customer sees before and after selecting a pickup point.
- Other shipping methods: the pickup map button change and the PRO pickup handling apply only to Colissimo relay methods. On a staging site, also check a Colissimo home delivery method to see that its shipping address is unchanged.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `colissimo-shipping-methods-for-woocommerce`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Colissimo shipping methods for WooCommerce?

It removes the Colissimo pickup widget outside checkout and adds the button style to the pickup map button at checkout. When PRO's "Local pickup" setting is enabled, PRO also treats Colissimo relay methods as local pickup.

### Is Colissimo shipping methods for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.5.0. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.2.

### Does the Colissimo pickup widget appear outside checkout?

No. The compatibility code removes the Colissimo pickup widget from the shipping methods everywhere except the checkout.

### Can PRO request the nearest Colissimo pickup point automatically?

Yes, when PRO's "Local pickup" setting is enabled. This setting is off by default. In Colissimo, enable "Select automatically the nearest relay point" under "Colissimo relay". If no pickup point is selected, PRO requests the default pickup point when the customer's shipping address, postcode, city and country are filled in.

### Does PRO show Colissimo order statuses in the order status bar?

No. PRO leaves Colissimo's own order statuses out of the PRO order status bar.

### Do I need to turn on the Colissimo shipping methods for WooCommerce compatibility code?

No. It loads automatically when Colissimo shipping methods for WooCommerce is active.

### What does PRO's Local pickup setting do?

PRO has its own "Local pickup" setting, which is separate from Colissimo shipping methods for WooCommerce and is off by default. When this setting is enabled, PRO removes the shipping address section when a local pickup shipping method is selected. It also makes PRO treat Colissimo relay methods as local pickup and use the selected or default Colissimo pickup point address.
