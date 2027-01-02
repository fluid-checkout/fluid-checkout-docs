---
title: "Hungarian Pickup Points Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Hungarian Pickup Points & Shipping Labels for WooCommerce. See how customers choose a pickup point at checkout."
sidebar_label: "Hungarian Pickup Points"
slug: /plugins/hungarian-pickup-points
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
        "name": "What does the compatibility code do for Hungarian Pickup Points & Shipping Labels for WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite shows the pickup point selection after the shipping methods, requires customers to select a pickup point and hides the shipping address section for these shipping methods. PRO adds changes for local pickup and the cart page. PRO treats Hungarian pickup point shipping methods as local pickup when PRO's \"Local pickup\" setting is enabled. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Is Hungarian Pickup Points & Shipping Labels for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.0.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.0.2."
        }
      },
      {
        "@type": "Question",
        "name": "When does the pickup point selection appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It appears only when a Hungarian pickup point shipping method is selected."
        }
      },
      {
        "@type": "Question",
        "name": "Can customers continue without selecting a pickup point?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Customers must select a pickup point before continuing. If none is selected, Lite shows \"Selecting a pickup point is required before proceeding.\""
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Hungarian Pickup Points & Shipping Labels for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Hungarian Pickup Points & Shipping Labels for WooCommerce is active."
        }
      },
      {
        "@type": "Question",
        "name": "What does the shipping summary show before a pickup point is selected?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It shows \"Pickup point not selected yet.\" After the customer selects a pickup point, the shipping summary shows the selected pickup point."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Hungarian Pickup Points & Shipping Labels for WooCommerce

Fluid Checkout has compatibility code for Hungarian Pickup Points & Shipping Labels for WooCommerce by Viszt Péter, available since Lite 3.0.2. Fluid Checkout shows the pickup point selection with the shipping methods at checkout and requires customers to choose a pickup point when a Hungarian pickup point shipping method is selected. Fluid Checkout PRO adds its own compatibility code since PRO 2.0.2.

We recommend that you check a pickup point shipping method and another shipping method on a staging site before going live. Place a test order with a pickup point and another with a different shipping method, and check the shipping and billing addresses saved on each order. With PRO, repeat with "Local pickup" on if your site will use that setting. PRO's "Local pickup" setting is off by default.

## Compatibility with Hungarian Pickup Points & Shipping Labels for WooCommerce

The compatibility code loads automatically when Hungarian Pickup Points & Shipping Labels for WooCommerce is active.

- Pickup point selection: Lite moves the pickup point selection from the order review to after the shipping methods at checkout. It shows this selection only when a Hungarian pickup point shipping method is selected.
- Selecting a pickup point: the "Pickup point" section has a "Select a pick-up point" button, or the custom label set in the shipping plugin. After the customer selects a pickup point, the section shows its name, shipping cost and address, with a "Modify" link.
- Required selection: customers must select a pickup point before continuing. If none is selected, Lite shows "Selecting a pickup point is required before proceeding."
- Shipping address: Lite hides the shipping address section when a Hungarian pickup point shipping method is selected. After checkout updates, Lite calls the shipping plugin's own function to show or hide the shipping address.
- Switching shipping methods: when another shipping method is selected, Lite sets the "ship to a different address" checkbox to checked after checkout updates.
- Shipping costs and summaries: Lite shows the pickup point cost on the shipping method and the selected pickup point in the shipping summary. After selection, the order summary shows the shipping method name and the selected cost.
- Pickup map country: when the customer opens the pickup map and the billing and shipping countries differ, Lite briefly uses the shipping country for the map, then restores the billing country.
- PRO Local pickup: when PRO's "Local pickup" setting is enabled, PRO treats Hungarian pickup point shipping methods as local pickup and uses the selected pickup point's details. PRO also adds the shipping country to the fields shown for the pickup shipping zone, prevents the pickup map from opening automatically when the shipping method changes, and shows the pickup point selection without a separate title. PRO's "Local pickup" setting is off by default.
- PRO Local pickup map and cart: when PRO's "Local pickup" setting is enabled, PRO briefly uses the country selected in the shipping zone field for the pickup map. PRO also refreshes the cart page when a pickup point is selected. PRO's "Local pickup" setting is off by default.
- PRO cart page: when cart page optimizations are enabled, PRO removes the shipping plugin's pickup point selection from the cart totals.

These are separate plugins with their own guides:

- [Local Pickup Plus compatibility](https://docs.fluidcheckout.com/compatibility/plugins/local-pickup-plus/)
- [Colissimo compatibility](https://docs.fluidcheckout.com/compatibility/plugins/colissimo/)

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with a Hungarian pickup point shipping method selected, before choosing a pickup point.](./img/hungarian-pickup-points-checkout.webp)

![Checkout with a selected pickup point and its Modify link.](./img/hungarian-pickup-points-selected.webp)

![Completed shipping summary showing the selected pickup point.](./img/hungarian-pickup-points-summary.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Hungarian Pickup Points & Shipping Labels for WooCommerce | Yes, since 3.0.2 | Included from Lite; additional PRO code since 2.0.2 |
| Pickup point selection, shipping address and summaries | Yes | Included from Lite |
| Pickup point shipping methods treated as local pickup | No dedicated compatibility code | Yes, when PRO's "Local pickup" setting is enabled; this setting is off by default |
| Pickup point selection removed from the PRO cart totals | No dedicated compatibility code | Yes, when cart page optimizations are enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Hungarian Pickup Points & Shipping Labels for WooCommerce is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Local pickup" > "Local pickup": removes the shipping address section when a local pickup shipping method is selected. PRO treats Hungarian pickup point shipping methods as local pickup only when this setting is enabled. Off by default.
- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.

## Known issues

- Shipping address: in version 5.1.1, Lite hides the shipping address section for Hungarian pickup point shipping methods but does not itself fill in shipping address data from the selected pickup point. Check the shipping and billing addresses on a staging site before going live.
- Pickup point selection: a pickup point counts as selected only when the shipping plugin returns a cost for it.
- Checkout pages: the Lite compatibility scripts load on the checkout page, but not on the order received and order pay pages.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `hungarian-pickup-points-for-woocommerce`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Hungarian Pickup Points & Shipping Labels for WooCommerce?

Lite shows the pickup point selection after the shipping methods, requires customers to select a pickup point and hides the shipping address section for these shipping methods. PRO adds changes for local pickup and the cart page. PRO treats Hungarian pickup point shipping methods as local pickup when PRO's "Local pickup" setting is enabled. This setting is off by default.

### Is Hungarian Pickup Points & Shipping Labels for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.0.2. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.0.2.

### When does the pickup point selection appear at checkout?

It appears only when a Hungarian pickup point shipping method is selected.

### Can customers continue without selecting a pickup point?

No. Customers must select a pickup point before continuing. If none is selected, Lite shows "Selecting a pickup point is required before proceeding."

### Do I need to turn on the Hungarian Pickup Points & Shipping Labels for WooCommerce compatibility code?

No. It loads automatically when Hungarian Pickup Points & Shipping Labels for WooCommerce is active.

### What does the shipping summary show before a pickup point is selected?

It shows "Pickup point not selected yet." After the customer selects a pickup point, the shipping summary shows the selected pickup point.
