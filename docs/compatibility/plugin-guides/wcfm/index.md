---
title: "WCFM Multivendor Marketplace and Fluid Checkout"
description: "Fluid Checkout has compatibility code for WCFM (WooCommerce Multivendor Marketplace). See how Lite shows delivery locations and what PRO adds for vendors."
sidebar_label: "WCFM"
slug: /plugins/wcfm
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
        "name": "Is compatibility with WCFM (WooCommerce Multivendor Marketplace) included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for WCFM (WooCommerce Multivendor Marketplace) since Lite 5.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WCFM (WooCommerce Multivendor Marketplace) since PRO 5.1.0."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "How do I turn on location input on a map at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on \"Checkout User Location\" in the multivendor plugin. It is off by default. The map appears only when the cart needs shipping and the multivendor plugin allows location input at checkout."
        }
      },
      {
        "@type": "Question",
        "name": "Which map services does the delivery location map use?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It uses Google Maps or Leaflet, according to the \"Map Library\" setting in the multivendor plugin."
        }
      },
      {
        "@type": "Question",
        "name": "What happens if the customer does not select a required delivery location?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The address remains incomplete, and placing the order shows \"Please select a delivery location on the map.\" If the location field is empty and a shipping address is needed, WooCommerce shows its own required field error instead."
        }
      },
      {
        "@type": "Question",
        "name": "Which setting turns on PRO's vendor pickup and multiple vendor handling?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on \"Local pickup\", a separate PRO setting in WP Admin > Fluid Checkout > Settings > \"Local pickup\". It is off by default. All PRO-specific compatibility code for this plugin runs only when this setting is on."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WCFM (WooCommerce Multivendor Marketplace)

Fluid Checkout has compatibility code for WCFM (WooCommerce Multivendor Marketplace) by WC Lovers, available since Lite 5.1.0. It shows the delivery location fields and map with the shipping details. Fluid Checkout PRO adds handling for vendor pickup and for carts with products from more than one vendor when its separate "Local pickup" setting is enabled. That setting is off by default.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Delivery location fields (Lite):

- Moves the delivery location fields from billing to shipping
- Puts the location field last
- Places the delivery location map after the shipping fields
- Outputs the fields separately when no shipping address is needed

When the delivery location fields are displayed, Lite shows them directly, instead of hiding them behind an optional fields link, and removes its validation icon from the location field. The map uses Google Maps or Leaflet, according to the multivendor plugin's map settings. Lite uses a modified copy of the multivendor plugin's checkout location script.

Local pickup (Lite): when every chosen shipping method has an ID starting with `local_pickup`, Lite hides the delivery location field and map and makes the location optional.

Address summary (Lite): Lite adds "Delivery Location", the location and its coordinates to the shipping address summary. If a required location or its coordinates are missing, Lite keeps the shipping address incomplete. When the customer places the order, it shows "Please select a delivery location on the map." If the location field is empty and a shipping address is needed, WooCommerce shows its own required field error instead.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with the delivery location field and map in the shipping address section.](./img/checkout-delivery-location.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Delivery location fields, map, local pickup and address summary | Yes | Same, PRO includes all Lite features |
| Multiple vendors | No dedicated compatibility code | PRO Local pickup is off by default. When it is on and the cart contains shippable products from more than one vendor group, PRO makes the customer select a shipping method for each package |
| Vendor pickup | No dedicated compatibility code | PRO Local pickup is off by default. When it is on, PRO uses the vendor's address as the pickup address and shows that address in the shipping method description |

## Vendor pickup and multiple vendors in PRO

PRO has a separate "Local pickup" setting in WP Admin > Fluid Checkout > Settings > "Local pickup". It is off by default. When it is enabled:

- If the cart contains shippable products from more than one vendor group, PRO makes the customer select a shipping method for each package.
- PRO uses the vendor's address as the pickup address.
- PRO removes the address from the multivendor plugin's pickup labels and shows it in the shipping method description.
- PRO recognizes saved multivendor pickup methods on orders.

![PRO checkout with packages from two vendors and vendor pickup.](./img/pro-vendor-pickup.webp)

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

These settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Checkout" > "Optional fields" | "Hide optional fields behind a link button" | On |
| PRO "Local pickup" | "Local pickup" | Off |

The PRO "Local pickup" setting is separate from the compatibility code and is off by default. All PRO-specific compatibility code for this plugin runs only when this setting is on.

The multivendor plugin has the following settings, along with "Google Map API Key":

| Setting | Options or default |
|---|---|
| "Checkout User Location" | Off by default |
| "Map Library" | "Open Street Map" or "Google Map" |

Before going live: on a staging site, select a location on the map and place a test order. Try placing an order without a required location, and check local pickup. With PRO, check vendor pickup and a cart with products from two vendors if you use PRO Local pickup, which is off by default.

## Known issues

- Local pickup: Lite hides the delivery location field and map only when every chosen shipping method has an ID starting with `local_pickup`. Check the delivery location fields with each of your pickup methods on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `wc-multivendor-marketplace`. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with WCFM (WooCommerce Multivendor Marketplace) included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for WCFM (WooCommerce Multivendor Marketplace) since Lite 5.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WCFM (WooCommerce Multivendor Marketplace) since PRO 5.1.0.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### How do I turn on location input on a map at checkout?

Turn on "Checkout User Location" in the multivendor plugin. It is off by default. The map appears only when the cart needs shipping and the multivendor plugin allows location input at checkout.

### Which map services does the delivery location map use?

It uses Google Maps or Leaflet, according to the "Map Library" setting in the multivendor plugin.

### What happens if the customer does not select a required delivery location?

The address remains incomplete, and placing the order shows "Please select a delivery location on the map." If the location field is empty and a shipping address is needed, WooCommerce shows its own required field error instead.

### Which setting turns on PRO's vendor pickup and multiple vendor handling?

Turn on "Local pickup", a separate PRO setting in WP Admin > Fluid Checkout > Settings > "Local pickup". It is off by default. All PRO-specific compatibility code for this plugin runs only when this setting is on.
