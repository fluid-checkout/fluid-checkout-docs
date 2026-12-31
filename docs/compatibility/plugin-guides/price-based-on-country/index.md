---
title: "WooCommerce Price Based on Country, Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for WooCommerce Price Based on Country. See how saved addresses set the customer countries at checkout."
sidebar_label: "WooCommerce Price Based on Country"
slug: /plugins/price-based-on-country
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for WooCommerce Price Based on Country?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, it sets the customer's billing and shipping countries when the checkout updates. For a logged-in customer using a saved Address Book address, it uses the countries of the selected saved address."
      }
    },
    {
      "@type": "Question",
      "name": "Is WooCommerce Price Based on Country compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It requires Fluid Checkout PRO and is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for WooCommerce Price Based on Country."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to enable Address Book to use this compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. PRO loads the compatibility code automatically when WooCommerce Price Based on Country is active. With Address Book enabled, a logged-in customer can use a saved address, and PRO then uses the countries of that address during checkout updates. The PRO setting \"Enable the address book feature\" is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "What happens in the shipping calculator?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the shipping calculator submits a country, PRO sets both the billing country and the shipping country to the shipping country. If a logged-in customer is using a saved Address Book shipping address, PRO uses the country of that address."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code change the prices or currencies set by WooCommerce Price Based on Country?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It does not change them directly. WooCommerce Price Based on Country still determines prices and currencies. With PRO, the compatibility code sets the customer's countries during checkout updates and in the shipping calculator."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the WooCommerce Price Based on Country compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when WooCommerce Price Based on Country is active and PRO is installed."
      }
    },
    {
      "@type": "Question",
      "name": "What happens if the customer selects a country manually in WooCommerce Price Based on Country?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO does not change the country when a checkout update or shipping calculator request includes a manual country selection from WooCommerce Price Based on Country. PRO also does not change the country on the page where the customer pays for an existing order."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Price Based on Country

Fluid Checkout PRO has compatibility code for WooCommerce Price Based on Country by Oscar Gare, available since PRO 5.0.0. During checkout updates, Fluid Checkout PRO passes the country of the customer's selected saved address to WooCommerce Price Based on Country. Fluid Checkout Lite has no compatibility code for WooCommerce Price Based on Country.

We recommend that you check the checkout with saved addresses in different countries on a staging site before going live. Use countries that have different prices or currencies. As a logged-in customer with Address Book enabled, switch between saved billing and shipping addresses and check the checkout totals. Also check what happens when the customer selects a country manually and then switches to a saved address in another country. As a guest and with Address Book disabled, change the country manually. Submit the cart shipping calculator with different countries, and repeat the checks with a cart that does not need shipping. After changing country pricing on staging, clear the site and CDN caches and compare a logged-out visitor in two separate browser sessions with a logged-in customer.

## Compatibility with WooCommerce Price Based on Country

This compatibility code requires PRO. It loads automatically when WooCommerce Price Based on Country is active.

- Checkout updates: during checkout updates, PRO sets the customer's billing and shipping countries before WooCommerce Price Based on Country loads its pricing. For a logged-in customer using a saved Address Book address, each country comes from the selected saved address. Otherwise, PRO keeps the customer's current country.
- Shipping calculator: when the shipping calculator submits a country, PRO sets both the billing country and the shipping country to the shipping country. For a logged-in customer using a saved Address Book shipping address, PRO uses the country of that address.
- Carts that do not need shipping: if the cart does not need shipping, PRO does not copy the billing address fields to the shipping address during checkout updates or when the customer places an order. This applies whether or not Address Book is enabled. Without this compatibility code, billing address fields are copied to the shipping address for these carts.
- Prices and currencies: WooCommerce Price Based on Country still determines prices and currencies. The compatibility code does not change them directly.

This compatibility code loads for the main WooCommerce Price Based on Country plugin. There is no separate compatibility code for its PRO add-on.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Flexible Shipping](https://docs.fluidcheckout.com/compatibility/plugins/flexible-shipping/) and [Packlink PRO Shipping](https://docs.fluidcheckout.com/compatibility/plugins/packlink-pro-shipping/).

![PRO checkout for a logged-in customer with saved addresses in different countries.](./img/woocommerce-price-based-on-country-saved-addresses.webp)

![PRO checkout after the customer selects a saved address in another country.](./img/woocommerce-price-based-on-country-address-change.webp)

![PRO cart shipping calculator for a logged-in customer.](./img/woocommerce-price-based-on-country-shipping-calculator.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Price Based on Country | No dedicated code | Yes, since 5.0.0 |
| Customer countries during checkout updates | No dedicated code | Yes |
| Customer countries in the shipping calculator | No dedicated code | Yes |
| Copying of billing address fields for carts that do not need shipping | No dedicated code | Disabled during checkout updates and when placing an order |
| Prices and currencies | No dedicated code | No direct change |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Price Based on Country is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings, under "Address book", the PRO setting "Enable the address book feature" is off by default. When a logged-in customer uses a saved Address Book address, PRO takes the customer's countries from that address during checkout updates.

## Known issues

- Lite: Lite has no compatibility code for WooCommerce Price Based on Country.
- Manual country selection: PRO does not change the country when a checkout update or shipping calculator request includes a manual country selection from WooCommerce Price Based on Country.
- Pay for order page: PRO does not change the country on the page where the customer pays for an existing order.
- Checking the checkout: check the checkout as a guest and as a logged-in customer on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-product-price-based-on-countries`.
- Cart after an address change: the cart can display the newly selected shipping address alongside the price for the previously selected country after the address is changed at checkout. Check the cart after changing the shipping country on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Price Based on Country?

With PRO, it sets the customer's billing and shipping countries when the checkout updates. For a logged-in customer using a saved Address Book address, it uses the countries of the selected saved address.

### Is WooCommerce Price Based on Country compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 5.0.0. Fluid Checkout Lite has no compatibility code for WooCommerce Price Based on Country.

### Do I need to enable Address Book to use this compatibility code?

No. PRO loads the compatibility code automatically when WooCommerce Price Based on Country is active. With Address Book enabled, a logged-in customer can use a saved address, and PRO then uses the countries of that address during checkout updates. The PRO setting "Enable the address book feature" is off by default.

### What happens in the shipping calculator?

When the shipping calculator submits a country, PRO sets both the billing country and the shipping country to the shipping country. If a logged-in customer is using a saved Address Book shipping address, PRO uses the country of that address.

### Does the compatibility code change the prices or currencies set by WooCommerce Price Based on Country?

It does not change them directly. WooCommerce Price Based on Country still determines prices and currencies. With PRO, the compatibility code sets the customer's countries during checkout updates and in the shipping calculator.

### Do I need to turn on the WooCommerce Price Based on Country compatibility code?

No. It loads automatically when WooCommerce Price Based on Country is active and PRO is installed.

### What happens if the customer selects a country manually in WooCommerce Price Based on Country?

PRO does not change the country when a checkout update or shipping calculator request includes a manual country selection from WooCommerce Price Based on Country. PRO also does not change the country on the page where the customer pays for an existing order.
