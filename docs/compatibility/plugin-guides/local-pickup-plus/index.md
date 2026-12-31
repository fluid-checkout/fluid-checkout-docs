---
title: "WooCommerce Local Pickup Plus and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Local Pickup Plus. See how PRO shows pickup locations, dates and times at checkout."
sidebar_label: "WooCommerce Local Pickup Plus"
slug: /plugins/local-pickup-plus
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
        "name": "What does the compatibility code do for WooCommerce Local Pickup Plus?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "With PRO, it shows the pickup location fields in the cart item details and the checkout order summary, and it shows the pickup date and time in the shipping summary. It hides the shipping address section when every package uses Local Pickup Plus."
        }
      },
      {
        "@type": "Question",
        "name": "Is WooCommerce Local Pickup Plus compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.0.3. Fluid Checkout Lite has no compatibility code for WooCommerce Local Pickup Plus."
        }
      },
      {
        "@type": "Question",
        "name": "When does PRO hide the shipping address section with Local Pickup Plus?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "PRO hides the shipping address section at checkout when every package uses Local Pickup Plus. On order details, PRO hides it when an order has two or more shipping methods and all of them are Local Pickup Plus."
        }
      },
      {
        "@type": "Question",
        "name": "Can customers choose a different pickup option for each item?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Not when Fluid Checkout PRO's own Local pickup feature is enabled. That setting turns off the Local Pickup Plus option to choose pickup for each item. Fluid Checkout PRO's Local pickup feature is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the WooCommerce Local Pickup Plus compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when WooCommerce Local Pickup Plus is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "Can I keep using the enhanced select fields with Local Pickup Plus?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. In version 5.1.1, with WooCommerce Local Pickup Plus and PRO active, the compatibility code turns off \"Enhanced select fields\" on the pages that customers see, so the site uses Select2 even if that setting is on. Check the dropdowns at checkout on a staging site before going live."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Local Pickup Plus

Fluid Checkout PRO has compatibility code for WooCommerce Local Pickup Plus by SkyVerge, available since PRO 2.0.3. Fluid Checkout PRO shows the pickup location, date and time, and hides the shipping address section when every package uses Local Pickup Plus. Fluid Checkout Lite has no compatibility code for WooCommerce Local Pickup Plus.

We recommend that you check a pickup order on a staging site before going live. Check an order with pickup only, an order with several packages that mix pickup and shipping, and the order pay page.

## Compatibility with WooCommerce Local Pickup Plus

This compatibility code requires PRO. It loads automatically when WooCommerce Local Pickup Plus is active.

- Pickup location fields: PRO removes the original Local Pickup Plus cart item and checkout item fields from all pages that customers see on the site. It shows the pickup location and handling fields in the PRO cart item details and in the item details of the checkout order summary, when the pickup method is available. These original fields are replaced only where PRO shows its own cart item details or order summary item details.
- Shipping packages: when there is more than one shipping package, PRO shows the package names.
- Pickup date and time: PRO adds the pickup date and time to the summary of each shipping package. PRO uses the selected pickup location address and does not show its own pickup information in the description of Local Pickup Plus methods.
- Shipping address: when every package uses Local Pickup Plus, PRO hides the shipping address section at checkout and marks it as complete. It does not offer the shipping address as the billing address. On order details, PRO hides the shipping address section when an order has two or more shipping methods and all of them are Local Pickup Plus.
- PRO Local pickup: PRO has its own "Local pickup" setting, which is separate from the WooCommerce Local Pickup Plus plugin and is off by default. When this setting is enabled, customers cannot choose a different pickup option for each item through Local Pickup Plus, and PRO sets item handling to automatic. When the customer chooses pickup and a Local Pickup Plus method is selected, PRO moves eligible items into the pickup package.
- Cart and order pay: PRO refreshes the cart after the customer changes an item between pickup and shipping. On the PRO order pay page, PRO shows the pickup location, address and items of each package.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![PRO checkout with all packages set to Local Pickup Plus, showing the pickup date and time.](./img/local-pickup-plus-checkout.webp)

![PRO order pay page with Local Pickup Plus pickup details.](./img/local-pickup-plus-order-pay.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Local Pickup Plus | No dedicated code | Yes, since 2.0.3 |
| Pickup location fields, pickup date and time | No dedicated code | Yes |
| Shipping address hidden when every package uses Local Pickup Plus | No dedicated code | Yes |
| Use with PRO "Local pickup" setting | No dedicated code | Yes, when PRO's "Local pickup" setting is enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Local Pickup Plus is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings, under "Local pickup", the PRO setting "Local pickup" is off by default. This setting is separate from the WooCommerce Local Pickup Plus plugin. When it is enabled, customers cannot choose a different pickup option for each item through Local Pickup Plus. If your site lets customers choose pickup for individual items through Local Pickup Plus, leave PRO's "Local pickup" setting off.

## Known issues

- Lite: Lite has no compatibility code for WooCommerce Local Pickup Plus.
- Enhanced select fields: in version 5.1.1, with WooCommerce Local Pickup Plus and PRO active, "Enhanced select fields" can still be enabled in WP Admin > Fluid Checkout > Settings > "Tools" > "Utilities". This setting is off by default. The compatibility code turns off "Enhanced select fields" on the pages that customers see, so the site uses Select2 even if that setting is on. Check the dropdowns at checkout on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-shipping-local-pickup-plus`.
- Pickup location dropdown: with Fluid Checkout PRO, when customers select a pickup location for individual items, the pickup location dropdown can extend beyond its container on the cart page and in the checkout order summary. Check the cart and checkout on a staging site before going live.
- Order pay page: with Fluid Checkout PRO, the order pay page does not display the pickup location and address when every item in the order is set to local pickup. Check the order pay page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Local Pickup Plus?

With PRO, it shows the pickup location fields in the cart item details and the checkout order summary, and it shows the pickup date and time in the shipping summary. It hides the shipping address section when every package uses Local Pickup Plus.

### Is WooCommerce Local Pickup Plus compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.0.3. Fluid Checkout Lite has no compatibility code for WooCommerce Local Pickup Plus.

### When does PRO hide the shipping address section with Local Pickup Plus?

PRO hides the shipping address section at checkout when every package uses Local Pickup Plus. On order details, PRO hides it when an order has two or more shipping methods and all of them are Local Pickup Plus.

### Can customers choose a different pickup option for each item?

Not when Fluid Checkout PRO's own Local pickup feature is enabled. That setting turns off the Local Pickup Plus option to choose pickup for each item. Fluid Checkout PRO's Local pickup feature is off by default.

### Do I need to turn on the WooCommerce Local Pickup Plus compatibility code?

No. It loads automatically when WooCommerce Local Pickup Plus is active and PRO is installed.

### Can I keep using the enhanced select fields with Local Pickup Plus?

No. In version 5.1.1, with WooCommerce Local Pickup Plus and PRO active, the compatibility code turns off "Enhanced select fields" on the pages that customers see, so the site uses Select2 even if that setting is on. Check the dropdowns at checkout on a staging site before going live.
