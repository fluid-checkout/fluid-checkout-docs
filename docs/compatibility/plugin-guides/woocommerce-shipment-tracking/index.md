---
title: "WooCommerce Shipment Tracking and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Shipment Tracking. See how customers view tracking details on their order page."
sidebar_label: "WooCommerce Shipment Tracking"
slug: /plugins/woocommerce-shipment-tracking
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for WooCommerce Shipment Tracking?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, it displays the tracking details on the customer's order page in My account. Customers can see the provider, tracking number and date, and open the tracking link."
      }
    },
    {
      "@type": "Question",
      "name": "Is WooCommerce Shipment Tracking compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It requires Fluid Checkout PRO and is available since PRO 1.4.4. Fluid Checkout Lite has no compatibility code for WooCommerce Shipment Tracking."
      }
    },
    {
      "@type": "Question",
      "name": "What does the customer see if an order has no tracking items?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO shows no tracking section on the order page in My account if the order has no tracking items."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code add tracking details to the checkout or emails?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It does not add tracking to the checkout, and it does not change the tracking plugin's output in emails or in the admin. Customers can see the tracking details that PRO adds on their order page in My account."
      }
    },
    {
      "@type": "Question",
      "name": "Does this compatibility code work with Advanced Shipment Tracking for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Advanced Shipment Tracking for WooCommerce by Zorem is a different plugin. This compatibility code does not load for it."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the WooCommerce Shipment Tracking compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when WooCommerce Shipment Tracking is active and PRO is installed."
      }
    },
    {
      "@type": "Question",
      "name": "Can I override the tracking template with my theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default. When the filter is enabled, a theme file myaccount/view-order-tracking.php can override PRO's tracking template."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Shipment Tracking

Fluid Checkout PRO has compatibility code for WooCommerce Shipment Tracking by WooCommerce, available since PRO 1.4.4. Fluid Checkout PRO displays the tracking details on the customer's order page in My account. Fluid Checkout Lite has no compatibility code for WooCommerce Shipment Tracking.

We recommend that you check the tracking details on an order page in My account on a staging site before going live. View an order as a logged-in customer before adding tracking, then add one shipment and several shipments and check each "Track" link. Also check that the order email still shows the tracking plugin's own output.

## Compatibility with WooCommerce Shipment Tracking

This compatibility code requires PRO. It loads automatically when WooCommerce Shipment Tracking is active.

- Order page in My account: on the customer's order page in My account, PRO replaces the tracking plugin's display with its own copy of the tracking display.
- Tracking details: PRO shows "Tracking Information" and a table with "Provider", "Tracking Number", "Date" and a "Track" link, which opens in a new tab. The tracking data comes from WooCommerce Shipment Tracking.
- Orders without tracking: if the order has no tracking items, PRO shows no tracking section on the order page.
- Checkout, emails and admin: this compatibility code does not add tracking to the checkout. It does not change the tracking plugin's output in emails or in the admin.

This page covers Shipment Tracking for WooCommerce by WooCommerce. Advanced Shipment Tracking for WooCommerce by Zorem is a different plugin, which does not load this compatibility code.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Shipping zones by drawing](https://docs.fluidcheckout.com/compatibility/plugins/shipping-zones-by-drawing/) and [Packlink PRO Shipping](https://docs.fluidcheckout.com/compatibility/plugins/packlink-pro-shipping/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Shipment Tracking | No dedicated code | Yes, since 1.4.4 |
| Tracking details on the order page in My account | No dedicated code | Yes |
| Emails and admin | No dedicated code | No change |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Shipment Tracking is active and PRO is installed.

## Known issues

- Lite: Lite has no compatibility code for WooCommerce Shipment Tracking.
- Tracking template: PRO uses its own copy of the tracking template. That copy works the same as the template in WooCommerce Shipment Tracking 2.5.2. Later changes to the tracking template in WooCommerce Shipment Tracking do not appear automatically in PRO's copy. After updating WooCommerce Shipment Tracking on a staging site, check the order page before updating your live site.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-shipment-tracking`.
- Purple theme: in version 5.1.1, with the Purple theme, the PRO order details overview and the Shipment Tracking table can extend beyond their container on desktop, hiding the order total. Check the order page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Shipment Tracking?

With PRO, it displays the tracking details on the customer's order page in My account. Customers can see the provider, tracking number and date, and open the tracking link.

### Is WooCommerce Shipment Tracking compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 1.4.4. Fluid Checkout Lite has no compatibility code for WooCommerce Shipment Tracking.

### What does the customer see if an order has no tracking items?

PRO shows no tracking section on the order page in My account if the order has no tracking items.

### Does the compatibility code add tracking details to the checkout or emails?

No. It does not add tracking to the checkout, and it does not change the tracking plugin's output in emails or in the admin. Customers can see the tracking details that PRO adds on their order page in My account.

### Does this compatibility code work with Advanced Shipment Tracking for WooCommerce?

No. Advanced Shipment Tracking for WooCommerce by Zorem is a different plugin. This compatibility code does not load for it.

### Do I need to turn on the WooCommerce Shipment Tracking compatibility code?

No. It loads automatically when WooCommerce Shipment Tracking is active and PRO is installed.

### Can I override the tracking template with my theme?

Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default. When the filter is enabled, a theme file myaccount/view-order-tracking.php can override PRO's tracking template.
