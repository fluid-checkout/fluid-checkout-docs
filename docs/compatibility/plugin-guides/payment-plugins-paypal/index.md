---
title: "Payment Plugins for PayPal WooCommerce Compatibility"
description: "Fluid Checkout has compatibility code for Payment Plugins for PayPal WooCommerce. See how checkout addresses are kept and how PRO places express buttons."
sidebar_label: "Payment Plugins for PayPal"
slug: /plugins/payment-plugins-paypal
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What happens to my address during a PayPal payment?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The compatibility code keeps the customer's previously saved checkout addresses and does not alter the address values PayPal uses."
      }
    },
    {
      "@type": "Question",
      "name": "Is this compatibility code included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the address handling and checkout styles for Payment Plugins for PayPal WooCommerce. Fluid Checkout PRO includes those features and adds the express checkout integration."
      }
    },
    {
      "@type": "Question",
      "name": "What happens if the customer cancels a PayPal payment?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "If the customer cancels in PayPal after clicking the button, the checkout page reloads to restore the original field values."
      }
    },
    {
      "@type": "Question",
      "name": "Where does PRO place the PayPal express buttons?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO moves the gateway's checkout express buttons into the express checkout section at the top of the checkout. Keep \"Express checkout\" enabled when using this feature."
      }
    },
    {
      "@type": "Question",
      "name": "Are PayPal buttons on the cart and product pages moved?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. PRO moves only the checkout express buttons. On the optimized cart page, PRO adjusts the spacing of PayPal express buttons."
      }
    },
    {
      "@type": "Question",
      "name": "Which gateway setting controls where the PayPal button appears?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "In the PayPal gateway by Payment Plugins, \"PayPal Payment Sections\" controls where the PayPal button appears. The gateway's own defaults for this setting are \"Cart Page\", \"Checkout Page\" and \"Order Pay\", with \"Express Checkout\" not selected."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Payment Plugins for PayPal WooCommerce

Fluid Checkout has compatibility code for Payment Plugins for PayPal WooCommerce. Fluid Checkout keeps the customer's checkout addresses consistent while the PayPal plugin updates address data, and restores the checkout if the customer cancels the PayPal payment. Fluid Checkout PRO moves this plugin's express buttons into the express checkout section at the top of the checkout. This page covers the Payment Plugins gateway, which is separate from WooCommerce PayPal Payments.

We recommend that you check PayPal payments on a staging site before going live.

## Compatibility with the PayPal gateway by Payment Plugins

When the customer clicks a PayPal button, Lite marks the address fields as possibly altered by PayPal. While they are marked, Lite handles addresses in these ways:

- Saved addresses: it does not save the updated billing and address fields over the addresses it already saved.
- Restoring addresses: it restores the saved customer address values when the checkout updates and before cart totals are calculated for PayPal shipping requests.
- Customer address values: during front-end REST requests and at the start of checkout processing, Lite skips its own changes to customer address values. It also skips them later in checkout processing when PayPal is selected. This applies whether or not the address fields are marked.
- Cancelled payment: if the customer cancels in PayPal after clicking the button, the checkout page reloads to restore the original field values.

The compatibility styles also hide the place order section in the order summary sidebar when PayPal is selected, and hide a duplicate Pay Later message that immediately follows another one.

## Express checkout with PRO

- Placement: PRO moves the gateway's checkout express buttons into the express checkout section.
- Button template: PRO removes the gateway's own "Express Checkout" title, boxed wrapper and "OR" divider, and hides the button area when no gateways are available.
- Order processing: PRO recognizes the gateway's requests and treats them as express checkout processing.
- Button layout: PRO arranges the express buttons in a centered column. With "Inline buttons", it shows them in one row on screens larger than tablet.
- Cart page: PRO adjusts the spacing of PayPal express buttons on the optimized cart page.
- Address book: PRO prevents its Address book from changing customer values used by PayPal during PayPal requests.

For more about this feature, see [Express checkout](https://fluidcheckout.com/docs/feature-express-checkout/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Address handling during PayPal payments | Yes | Included from Lite |
| Checkout reload after a cancelled PayPal payment | Yes | Included from Lite |
| Checkout styles | Yes | Included from Lite |
| Express buttons moved into the express checkout section | No | Yes |
| Express button and cart spacing styles | No | Yes |
| Address book kept from changing PayPal address values | Not applicable | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when the gateway is active.

The PRO express checkout settings are in "Express checkout".

- "Express checkout": enable "Enable the express checkout section" to show the express checkout section. This is off by default.
- "Inline buttons": enable "Display express checkout buttons in one line for larger screens" to show the buttons in one row on larger screens. This is off by default.
- "Required fields": "Ignore additional checkout required fields when paying with a compatible express checkout payment gateway" is on by default.

Find these settings in WP Admin > Fluid Checkout > Settings > Express checkout. Keep "Express checkout" enabled when using the PRO express buttons feature.

In the gateway, "PayPal Payment Sections" controls where the PayPal button appears. The gateway's own defaults for this setting are "Cart Page", "Checkout Page" and "Order Pay", with "Express Checkout" not selected. Also select "Express Checkout" under "PayPal Payment Sections" to use the PayPal express buttons in the PRO express checkout section.

## Known issues

- Lite: Lite does not move the gateway's express buttons into an express checkout section.
- Express checkout off (PRO): turn on "Express checkout" when PayPal express buttons are enabled in the gateway, and check it on a staging site before going live.
- Other pages: PRO moves only the checkout express buttons. Cart, product and mini-cart buttons are not moved.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `pymntpl-paypal-woocommerce` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What happens to my address during a PayPal payment?

The compatibility code keeps the customer's previously saved checkout addresses and does not alter the address values PayPal uses.

### Is this compatibility code included in Fluid Checkout Lite or PRO?

Lite includes the address handling and checkout styles for Payment Plugins for PayPal WooCommerce. Fluid Checkout PRO includes those features and adds the express checkout integration.

### What happens if the customer cancels a PayPal payment?

If the customer cancels in PayPal after clicking the button, the checkout page reloads to restore the original field values.

### Where does PRO place the PayPal express buttons?

PRO moves the gateway's checkout express buttons into the express checkout section at the top of the checkout. Keep "Express checkout" enabled when using this feature.

### Are PayPal buttons on the cart and product pages moved?

No. PRO moves only the checkout express buttons. On the optimized cart page, PRO adjusts the spacing of PayPal express buttons.

### Which gateway setting controls where the PayPal button appears?

In the PayPal gateway by Payment Plugins, "PayPal Payment Sections" controls where the PayPal button appears. The gateway's own defaults for this setting are "Cart Page", "Checkout Page" and "Order Pay", with "Express Checkout" not selected.
