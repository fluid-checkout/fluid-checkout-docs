---
title: "DPD Baltic Shipping Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for DPD Baltic Shipping. See how customers choose a DPD terminal at checkout and how PRO uses it as a pickup address."
sidebar_label: "DPD Baltic Shipping"
slug: /plugins/dpd-baltic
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
        "name": "Is DPD Baltic Shipping compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.0.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.0.5."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the DPD terminal selection appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Below the shipping packages, for the DPD parcels method."
        }
      },
      {
        "@type": "Question",
        "name": "Can a customer complete checkout without choosing a DPD terminal?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. When the customer chooses a DPD parcel method, the customer must choose a terminal."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO use the DPD terminal as a pickup address?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when PRO \"Local pickup\" is enabled. PRO \"Local pickup\" is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "When does the terminal selection show a map?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When DPD's Google map key is set. Otherwise, the terminal selection is a dropdown list."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the DPD Baltic Shipping compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when DPD Baltic Shipping is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with DPD Baltic Shipping

Fluid Checkout has compatibility code for DPD Baltic Shipping by dpdbaltics, available since Lite 3.0.5. Fluid Checkout moves the DPD Baltic Shipping terminal selection below the shipping packages for the DPD parcels method. Fluid Checkout PRO uses the selected terminal as a pickup address when its "Local pickup" setting is enabled. That setting is off by default.

We recommend that you check the DPD parcels method on a staging site before going live, and place a test order with a selected terminal. Check that the terminal is saved to the order, and try to complete checkout without choosing a terminal. With PRO, repeat with PRO "Local pickup" on if the client will use it, and check the order details. PRO "Local pickup" is off by default.

## Compatibility with DPD Baltic Shipping

The compatibility code loads automatically when DPD Baltic Shipping is active. The plugin folder must keep its original name, `woo-shipping-dpd-baltic`.

This compatibility code applies to the DPD parcels shipping method.

- Terminal selection position: Lite moves the DPD terminal selection below the shipping packages.
- Terminal selection display: Lite shows the terminal selection as a labeled form field. It uses a map when DPD's Google map key is set, and a dropdown list otherwise.
- Required terminal: Lite saves the selected terminal. When a customer chooses a DPD parcel method, the customer must choose a terminal before completing checkout.
- Review text: By default, Lite adds the selected terminal name to the shipping method review text. A developer can turn this off with the filter fc_add_pickup_point_info_as_review_text_lines. With PRO, the Lite compatibility code does not add this terminal name to the review text when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default.
- PRO local pickup: when PRO "Local pickup" is enabled, PRO treats the DPD parcels method as a local pickup method. The selected terminal's company, street, city, postcode and country become the pickup address. When determining the pickup shipping zone, PRO also uses the shipping country. PRO "Local pickup" is off by default.
- PRO order details: when both PRO "Local pickup" and the PRO order received feature are enabled, PRO removes the DPD terminal row from the order details to avoid showing duplicate pickup information. PRO "Local pickup" is off by default, and the PRO order received feature is on by default.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for DPD Baltic Shipping | Yes, since 3.0.5 | Included from Lite; additional PRO code since 2.0.5 |
| Terminal selection for the DPD parcels method | Yes | Included from Lite |
| Required terminal and review text | Yes | Included from Lite |
| Terminal as a local pickup address | No change | Yes, when PRO "Local pickup" is enabled; this setting is off by default |
| Duplicate terminal information in order details | No change | Removes the DPD terminal row when PRO "Local pickup" and the PRO order received feature are enabled; "Local pickup" is off by default |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when DPD Baltic Shipping is active.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

- PRO "Local pickup": off by default. Required for PRO to treat DPD terminals as pickup addresses.
- PRO order received feature: on by default. Required, together with PRO "Local pickup" (off by default), to remove the duplicate DPD terminal row from the order details.

DPD Baltic Shipping settings:

- DPD's Google map key: when set, the terminal selection uses a map. Otherwise, it uses a dropdown list.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is DPD Baltic Shipping compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.0.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.0.5.

### Where does the DPD terminal selection appear at checkout?

Below the shipping packages, for the DPD parcels method.

### Can a customer complete checkout without choosing a DPD terminal?

No. When the customer chooses a DPD parcel method, the customer must choose a terminal.

### Does PRO use the DPD terminal as a pickup address?

Yes, when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default.

### When does the terminal selection show a map?

When DPD's Google map key is set. Otherwise, the terminal selection is a dropdown list.

### Do I need to turn on the DPD Baltic Shipping compatibility code?

No. It loads automatically when DPD Baltic Shipping is active.
