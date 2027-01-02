---
title: "GLS Shipping for WooCommerce and Fluid Checkout"
description: "Fluid Checkout has compatibility code for GLS Shipping for WooCommerce. See how customers choose pickup points at checkout and how those choices are saved."
sidebar_label: "GLS Shipping"
slug: /plugins/gls-shipping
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
        "name": "Is compatibility with GLS Shipping for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for GLS Shipping for WooCommerce since Lite 3.2.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for GLS Shipping for WooCommerce since PRO 2.2.1."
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
        "name": "Where is the selected pickup point saved?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite keeps the selected pickup point separately for each shipping method during checkout and saves it to the order."
        }
      },
      {
        "@type": "Question",
        "name": "Can a customer continue without selecting a pickup point?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No, not with a parcel shop or parcel locker method. The shipping method step remains incomplete until the customer selects a pickup point."
        }
      },
      {
        "@type": "Question",
        "name": "Can parcel shops and parcel lockers use local pickup?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, with PRO, when PRO \"Local pickup\" is enabled. PRO \"Local pickup\" is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover other shipping plugins?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "This page covers only the plugin in the folder `gls-shipping-for-woocommerce`. The separate plugin GLS for WooCommerce has its own compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "What does PRO's Local pickup setting do?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO \"Local pickup\" removes the shipping address section when a local pickup shipping method is selected. It is off by default, and all PRO-specific changes for this shipping plugin require this setting."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with GLS Shipping for WooCommerce

Fluid Checkout has compatibility code for GLS Shipping for WooCommerce, available since Lite 3.2.2. It shows the pickup point selection at checkout, remembers the selected point and saves it to the order. Fluid Checkout PRO can use parcel shops and parcel lockers in its local pickup flow. PRO "Local pickup" is off by default.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off. The plugin folder must keep its original name, `gls-shipping-for-woocommerce`.

Pickup point selection (Lite): Lite moves the shipping plugin's pickup point selection from the shipping method label to below the shipping packages at checkout. Checkout refreshes when the customer chooses a point on the shipping plugin's map.

![Checkout with a parcel shop or parcel locker shipping method selected and the pickup point selection button.](./img/gls-shipping-checkout-pickup-point-selection.webp)

Selected pickup point (Lite): Lite shows the selected pickup point's name, address and country. When a pickup point is selected, it also adds the selected pickup address to the shipping method review text by default. There is no admin setting for this. When PRO "Local pickup" is enabled, PRO shows the pickup address in its own review line instead. PRO "Local pickup" is off by default.

![Checkout showing the name, address and country of the selected pickup point.](./img/gls-shipping-checkout-pickup-point-selected.webp)

Saving the pickup point (Lite): Lite keeps the selected pickup point for each shipping method and saves it to the order. Changing the shipping method removes the temporary pickup data input from the checkout form. When saving the order, Lite also removes the shipping plugin's own server-side check for the pickup point selection and saves the pickup point from its own checkout field. Lite saves no pickup point when that field is empty.

Validation (Lite): for parcel shop and parcel locker methods, the shipping method step remains incomplete until the customer selects a pickup point. Browser validation shows "Selecting a pickup point is required before proceeding."

![Checkout validation message saying that selecting a pickup point is required before proceeding.](./img/gls-shipping-checkout-pickup-point-required.webp)

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Pickup point selection, saving and validation | Yes | Same, PRO includes all Lite features |
| Local pickup flow | No dedicated compatibility code | Treats parcel shop and parcel locker methods as local pickup when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default. |
| Order details and order emails | No dedicated compatibility code | Removes the shipping plugin's own pickup information when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default. |

## Local pickup in PRO

When PRO "Local pickup" is enabled, PRO treats the shipping plugin's parcel shop and parcel locker methods as local pickup. PRO passes the selected pickup point to the local pickup address and hides the description for choosing a pickup location on the cart page. PRO "Local pickup" is off by default.

When PRO "Local pickup" is enabled, PRO removes the shipping plugin's own pickup information from order details and order emails. PRO "Local pickup" is off by default.

![PRO checkout with a selected pickup point and local pickup enabled.](./img/gls-shipping-pro-checkout-local-pickup.webp)

## Recommended settings

No setting turns this compatibility on or off. The compatibility code loads automatically.

This PRO setting is in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Local pickup" > "Local pickup" | "Local pickup" | Off |

Before going live: on a staging site, choose a parcel shop or parcel locker method at checkout and select a pickup point. Place a test order and check that the pickup point is saved to the order. Also check the validation message without selecting a pickup point. Check both a parcel shop and a parcel locker method that your site uses. With PRO, if PRO "Local pickup" is enabled, check that the pickup point still appears in the order details and order emails. PRO "Local pickup" is off by default.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with GLS Shipping for WooCommerce included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for GLS Shipping for WooCommerce since Lite 3.2.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for GLS Shipping for WooCommerce since PRO 2.2.1.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### Where is the selected pickup point saved?

Lite keeps the selected pickup point separately for each shipping method during checkout and saves it to the order.

### Can a customer continue without selecting a pickup point?

No, not with a parcel shop or parcel locker method. The shipping method step remains incomplete until the customer selects a pickup point.

### Can parcel shops and parcel lockers use local pickup?

Yes, with PRO, when PRO "Local pickup" is enabled. PRO "Local pickup" is off by default.

### Does this compatibility code cover other shipping plugins?

This page covers only the plugin in the folder `gls-shipping-for-woocommerce`. The separate plugin GLS for WooCommerce has its own compatibility code.

### What does PRO's Local pickup setting do?

PRO "Local pickup" removes the shipping address section when a local pickup shipping method is selected. It is off by default, and all PRO-specific changes for this shipping plugin require this setting.
