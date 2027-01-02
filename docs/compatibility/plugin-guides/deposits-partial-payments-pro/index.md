---
title: "Deposits & Partial Payments for WooCommerce (Pro)"
description: "Fluid Checkout PRO has compatibility code for Deposits & Partial Payments for WooCommerce (Pro). See how PRO handles deposit buttons and deposit orders."
sidebar_label: "Deposits Partial Payments Pro"
slug: /plugins/deposits-partial-payments-pro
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
        "name": "Is compatibility with Deposits & Partial Payments for WooCommerce (Pro) included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.0.4. Fluid Checkout Lite has no compatibility code for Deposits & Partial Payments for WooCommerce (Pro)."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the deposit button appear at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When \"Enable deposits on checkout page\" is on in the deposit plugin, PRO moves the deposit button to the payment step. This setting is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are the order details shown on the order received page for partial payments?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, when the deposit plugin's front-end component is present. PRO keeps the order details table for partial payment orders."
        }
      },
      {
        "@type": "Question",
        "name": "How do customers pay the remaining balance of a deposit order?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "For deposit orders, customers use the pay action, which PRO renames to \"Pay balance\"."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. There is no admin setting that turns this compatibility on or off. This compatibility code requires PRO."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Deposits & Partial Payments for WooCommerce (Pro)

Fluid Checkout PRO has compatibility code for Deposits & Partial Payments for WooCommerce (Pro) by Acowebs, available since PRO 2.0.4. It keeps the order details on the order received page for partial payments and adjusts the checkout and order information for deposits. Fluid Checkout Lite has no compatibility code for this plugin.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

This compatibility code requires PRO. This page covers the plugin in the folder `deposits-partial-payments-for-woocommerce-pro`. There is no admin setting that turns this compatibility on or off.

Deposit button (PRO): when "Enable deposits on checkout page" is on in the deposit plugin, PRO moves the deposit button from after the order total to the payment step. This setting is off by default.

![PRO checkout payment step with the deposit button, with deposits on the checkout page enabled.](./img/deposits-partial-payments-pro-checkout.webp)

Order received page (PRO): for partial payment orders, the deposit plugin normally removes the order details table and the order again button. The deposit compatibility code prevents that removal, so the order details table remains. This change requires the deposit plugin's front-end component.

Partial payments summary (PRO): PRO replaces the deposit plugin's output for the partial payments summary and adds order details table styles. The deposit plugin itself shows the partial payments summary only on the My account page.

![My account page with the partial payments summary, with PRO active.](./img/deposits-partial-payments-pro-my-account.webp)

Order details and payments (PRO): PRO makes the following changes for deposit orders:

- On the order received page, when the payment type is deposit and the order has a parent order, PRO uses the parent order ID.
- PRO renames the pay action to "Pay balance".
- PRO uses the payment method title of the first scheduled payment in the overview.

This page covers the Pro edition of the deposit plugin, not the free plugin Deposits & Partial Payments for WooCommerce.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | No dedicated code | Yes, since 2.0.4 |
| Deposit button | No dedicated code | Moves the button to the payment step when "Enable deposits on checkout page" is on; this setting is off by default |
| Order received page | No dedicated code | Keeps the order details table for partial payment orders |
| Partial payments summary | No dedicated code | Replaces the summary output and adds order details table styles; the deposit plugin shows this summary only on the My account page. |
| Deposit orders | No dedicated code | Adjusts the order ID, renames the pay action to "Pay balance" and sets the payment method title in the overview |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility on or off.

Deposit plugin setting:

| Setting | Default |
|---|---|
| "Enable deposits on checkout page" | Off |

According to the deposit plugin's help text, enabling this setting disables product based deposits.

Before going live, check the following on a staging site with PRO:

- Check the deposit button at checkout, using the deposit settings your site uses.
- Place a test order with a deposit, using a payment gateway in sandbox or test mode. Check the deposit recorded on the order and the order details on the order received page.
- Open the deposit order and use "Pay balance" to pay the remaining balance in sandbox or test mode. Check the resulting orders and the partial payments summary on the My account page.

Before handover, switch the live site to the client's live payment gateway settings.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Deposits & Partial Payments for WooCommerce (Pro) included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.0.4. Fluid Checkout Lite has no compatibility code for Deposits & Partial Payments for WooCommerce (Pro).

### Where does the deposit button appear at checkout?

When "Enable deposits on checkout page" is on in the deposit plugin, PRO moves the deposit button to the payment step. This setting is off by default.

### Are the order details shown on the order received page for partial payments?

Yes, when the deposit plugin's front-end component is present. PRO keeps the order details table for partial payment orders.

### How do customers pay the remaining balance of a deposit order?

For deposit orders, customers use the pay action, which PRO renames to "Pay balance".

### Do I need to turn on compatibility with this plugin?

No. There is no admin setting that turns this compatibility on or off. This compatibility code requires PRO.
