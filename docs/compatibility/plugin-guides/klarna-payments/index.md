---
title: "Klarna Payments for WooCommerce Compatibility Guide"
description: "Fluid Checkout Lite has compatibility code for Klarna Payments for WooCommerce. See how it handles the Klarna Payments scripts on the multi-step checkout."
sidebar_label: "Klarna Payments"
slug: /plugins/klarna-payments
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Klarna Payments for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout Lite has compatibility code for Klarna Payments for WooCommerce. For Klarna Payments versions below 4.6.0, it replaces the Klarna Payments checkout script with its own copy. It also turns off the checkout update before the customer leaves the page."
      }
    },
    {
      "@type": "Question",
      "name": "What is the difference between Klarna Payments and Kustom Checkout (formerly Klarna Checkout)?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "They are separate plugins. Fluid Checkout has separate compatibility code for each of them. This page covers Klarna Payments only. For Kustom Checkout, see Compatibility with plugin Klarna Checkout for WooCommerce."
      }
    },
    {
      "@type": "Question",
      "name": "Is Klarna Payments compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Klarna Payments code of its own, so the compatibility code works the same with PRO."
      }
    },
    {
      "@type": "Question",
      "name": "Which Klarna Payments versions use the Fluid Checkout script replacement?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The script replacement applies to Klarna Payments versions below 4.6.0. For Klarna Payments 4.6.0 and later, it is skipped, because Klarna Payments 4.6.0 added support for Fluid Checkout."
      }
    },
    {
      "@type": "Question",
      "name": "Are there any Fluid Checkout settings for Klarna Payments?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no Fluid Checkout settings specific to Klarna Payments. The compatibility code applies on its own when Klarna Payments for WooCommerce is active."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Klarna Payments for WooCommerce

Fluid Checkout Lite has compatibility code for Klarna Payments for WooCommerce. For Klarna Payments versions below 4.6.0, it replaces the Klarna Payments checkout script with its own copy. It also turns off the checkout update before the customer leaves the page. Fluid Checkout PRO adds no Klarna Payments code of its own.

Klarna Payments is a different plugin from Kustom Checkout (formerly Klarna Checkout), which has its own compatibility code.

We recommend that you check Klarna Payments in the Payment step on a staging site before going live.

## Klarna Payments and Kustom Checkout

Klarna Payments for WooCommerce and Kustom Checkout for WooCommerce (formerly Klarna Checkout for WooCommerce) are separate plugins. Fluid Checkout has separate compatibility code for each of them.

This page covers Klarna Payments only. For Kustom Checkout, see [Compatibility with plugin Klarna Checkout for WooCommerce](https://docs.fluidcheckout.com/compatibility/plugins/klarna-checkout/).

## Compatibility with Klarna Payments for WooCommerce

- Script replacement: on the checkout page, and only for Klarna Payments versions below 4.6.0, the compatibility code replaces the Klarna Payments checkout script with its own copy of the script.
- Script dependencies: the replacement script loads with the WooCommerce checkout script and the BlockUI script. For Klarna Payments 4.4.0 and later, it also loads with the Klarna Payments script.
- Place order button: the replacement script adds the Fluid Checkout place order button to the buttons Klarna Payments uses, because more than one place order button can be on the same page.
- Klarna Payments 4.6.0 and later: the script replacement is skipped. Klarna Payments 4.6.0 added support for Fluid Checkout, and later versions add the Fluid Checkout place order button themselves.
- Leaving the page: for all Klarna Payments versions, the compatibility code turns off the checkout update before the customer leaves the page. For saved checkout data, see  [Saved checkout data](https://fluidcheckout.com/docs/feature-saved-checkout-data/) .
- Loading: the compatibility code loads only when Klarna Payments for WooCommerce is active.

Klarna Payments for WooCommerce is listed under payment gateways on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list, separately from Kustom Checkout.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Klarna Payments script replacement, for versions below 4.6.0 | Yes | Same, from Lite code |
| Checkout update before leaving the page turned off, for all versions | Yes | Same, from Lite code |
| Klarna Payments compatibility file in PRO | Not applicable | None |

## Recommended settings

There are no Fluid Checkout settings specific to Klarna Payments. The compatibility code applies on its own when Klarna Payments for WooCommerce is active.

## Known issues

- Place order button: check that the Klarna Payments place order flow works on a staging site before going live.
- Saved checkout data: check Klarna Payments together with saved checkout data on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Klarna Payments for WooCommerce?

Fluid Checkout Lite has compatibility code for Klarna Payments for WooCommerce. For Klarna Payments versions below 4.6.0, it replaces the Klarna Payments checkout script with its own copy. It also turns off the checkout update before the customer leaves the page.

### What is the difference between Klarna Payments and Kustom Checkout (formerly Klarna Checkout)?

They are separate plugins. Fluid Checkout has separate compatibility code for each of them. This page covers Klarna Payments only. For Kustom Checkout, see [Compatibility with plugin Klarna Checkout for WooCommerce](https://docs.fluidcheckout.com/compatibility/plugins/klarna-checkout/).

### Is Klarna Payments compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Klarna Payments code of its own, so the compatibility code works the same with PRO.

### Which Klarna Payments versions use the Fluid Checkout script replacement?

The script replacement applies to Klarna Payments versions below 4.6.0. For Klarna Payments 4.6.0 and later, it is skipped, because Klarna Payments 4.6.0 added support for Fluid Checkout.

### Are there any Fluid Checkout settings for Klarna Payments?

No. There are no Fluid Checkout settings specific to Klarna Payments. The compatibility code applies on its own when Klarna Payments for WooCommerce is active.
