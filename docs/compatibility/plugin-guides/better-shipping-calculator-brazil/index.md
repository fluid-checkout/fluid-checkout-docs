---
title: "Campos Checkout Brasileiro and Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Campos Checkout Brasileiro para WooCommerce. See how PRO expands the cart shipping calculator for saved addresses."
sidebar_label: "Campos Checkout Brasileiro"
slug: /plugins/better-shipping-calculator-brazil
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
        "name": "Is compatibility with Campos Checkout Brasileiro para WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO. Fluid Checkout Lite has no compatibility code for Campos Checkout Brasileiro para WooCommerce."
        }
      },
      {
        "@type": "Question",
        "name": "When does the shipping calculator start expanded on the PRO cart?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the customer is logged in, PRO Address book is enabled and the customer has at least one saved shipping address. PRO Address book is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when this plugin is active in its original folder and PRO is installed. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_pro_enable_compat_plugin_woo-better-shipping-calculator-for-brazil controls the PRO compatibility code and is enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Campos Checkout Brasileiro para WooCommerce

Fluid Checkout PRO has compatibility code for Campos Checkout Brasileiro para WooCommerce by Link Nacional, formerly listed as Calculadora de frete melhorada para lojas brasileiras. When a logged-in customer has saved shipping addresses in PRO Address book, the shipping calculator on the PRO cart page starts expanded. Fluid Checkout Lite has no compatibility code for Campos Checkout Brasileiro para WooCommerce.

We recommend that you check the PRO cart on a staging site before going live.

## Compatibility with this plugin

This compatibility code requires PRO. It loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Shipping calculator (PRO): on the PRO cart page, PRO initially expands the shipping calculator when all of these apply:

- The customer is logged in
- PRO Address book is enabled. It is off by default.
- The customer has at least one saved shipping address

Shipping calculator button (PRO): on the PRO cart page, PRO shows the button that opens the shipping calculator when the page has saved shipping addresses, and hides that button otherwise. The Brazilian plugin itself hides this button and always displays the calculator form.

Both changes apply only to the PRO cart page. There is no dedicated change for the checkout.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). [Brazilian Market on WooCommerce compatibility](https://docs.fluidcheckout.com/compatibility/plugins/brazilian-market/) covers a different plugin, which adds CPF and CNPJ checks and Brazilian address fields.

![PRO cart page for a logged-in customer with saved shipping addresses, with the shipping calculator expanded.](./img/better-shipping-calculator-brazil-pro-cart-calculator-expanded.webp)

![PRO cart page for a guest customer.](./img/better-shipping-calculator-brazil-pro-cart-guest.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | None | Yes |
| Expanded shipping calculator on the PRO cart | No dedicated code | Expands the calculator for logged-in customers with saved shipping addresses in PRO Address book |
| Shipping calculator button on the PRO cart | No dedicated code | Shows the button when the page has saved shipping addresses, and hides it otherwise |

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically when this plugin is active and PRO is installed.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Cart optimizations" | "Enable cart page optimizations" | On |
| "Address book" | "Enable the address book feature" | Off |

The WooCommerce shipping calculator is on by default.

Before going live: on a staging site, open the PRO cart as a logged-in customer with a saved shipping address, and check the shipping calculator and its button. Repeat as a guest customer and as a logged-in customer without saved shipping addresses.

## Known issues

- Lite: Lite has no compatibility code for this plugin.
- Customers without saved addresses: the change to the expanded calculator affects only logged-in customers with saved shipping addresses in PRO Address book. Guests and customers without saved shipping addresses keep the existing initial state. Check the shipping calculator for each type of customer on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woo-better-shipping-calculator-for-brazil`. Check the plugin folder and the PRO cart on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Campos Checkout Brasileiro para WooCommerce included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO. Fluid Checkout Lite has no compatibility code for Campos Checkout Brasileiro para WooCommerce.

### When does the shipping calculator start expanded on the PRO cart?

When the customer is logged in, PRO Address book is enabled and the customer has at least one saved shipping address. PRO Address book is off by default.

### Do I need to turn on compatibility with this plugin?

No. It loads automatically when this plugin is active in its original folder and PRO is installed. There is no admin setting that turns it on or off.

### Can a developer turn off the compatibility code for this plugin?

Yes. The developer filter fc_pro_enable_compat_plugin_woo-better-shipping-calculator-for-brazil controls the PRO compatibility code and is enabled by default.
