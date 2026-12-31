---
title: "Mercado Pago for WooCommerce Compatibility Guide"
description: "Fluid Checkout Lite has compatibility code for Mercado Pago payments for WooCommerce. See how checkout updates on tab changes and the payment panel styles work."
sidebar_label: "Mercado Pago"
slug: /plugins/mercado-pago
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Mercado Pago payments for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout Lite has compatibility code for Mercado Pago payments for WooCommerce. It stops checkout updates when the tab is hidden or shown again. The compatibility styles adjust the Mercado Pago payment panels and make the payment iframes full width."
      }
    },
    {
      "@type": "Question",
      "name": "Is Mercado Pago compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Mercado Pago code of its own, so the compatibility code works the same with PRO."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout update the checkout when I switch browser tabs with Mercado Pago active?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "By default, the checkout updates when the tab is hidden or shown again. When Mercado Pago payments for WooCommerce is active, the compatibility code turns these updates off."
      }
    },
    {
      "@type": "Question",
      "name": "How do the Mercado Pago payment panels look in the Payment step?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The compatibility styles remove the padding and the background from the Mercado Pago payment panels. They also make the payment iframes full width."
      }
    },
    {
      "@type": "Question",
      "name": "Are there any Fluid Checkout settings for Mercado Pago?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no Fluid Checkout settings specific to Mercado Pago. The compatibility code applies on its own when Mercado Pago payments for WooCommerce is active."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Mercado Pago Payments for WooCommerce

Fluid Checkout Lite has compatibility code for Mercado Pago payments for WooCommerce. It stops checkout updates when the tab is hidden or shown again. The compatibility styles adjust the Mercado Pago payment panels and make the payment iframes full width. Fluid Checkout PRO adds no Mercado Pago code of its own.

We recommend that you check the Mercado Pago payment methods on a staging site before going live.

## Compatibility with Mercado Pago Payments for WooCommerce

- Tab changes: by default, the checkout updates when the tab is hidden or shown again. With Mercado Pago active, the compatibility code turns these updates off.
- Payment panel styles: the compatibility styles remove the padding and the background from the Mercado Pago payment panels.
- Payment iframes: the compatibility styles make the Mercado Pago payment iframes full width.
- Loading: the compatibility code loads only when Mercado Pago payments for WooCommerce is active.

Mercado Pago payments for WooCommerce is listed under payment gateways on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

## Checkout updates when switching tabs

By default, the checkout updates when the tab is hidden or shown again. When Mercado Pago payments for WooCommerce is active, the compatibility code stops these updates.

## Payment panel and iframe styles

The compatibility styles make two changes to the Mercado Pago payment panels:

- They remove the padding and the background from the payment panels.
- They make the payment iframes full width.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout updates on tab visibility change turned off | Yes | Same, from Lite code |
| Payment panel and iframe styles | Yes | Same, from Lite code |
| Mercado Pago compatibility file in PRO | Not applicable | None |

## Recommended settings

There are no Fluid Checkout settings specific to Mercado Pago. The compatibility code applies on its own when Mercado Pago payments for WooCommerce is active.

## Known issues

- Payment methods: check each Mercado Pago payment method you offer on a staging site before going live.
- Other plugins: if you use Mercado Pago together with other plugins that change the checkout, check the Payment step on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Mercado Pago payments for WooCommerce?

Fluid Checkout Lite has compatibility code for Mercado Pago payments for WooCommerce. It stops checkout updates when the tab is hidden or shown again. The compatibility styles adjust the Mercado Pago payment panels and make the payment iframes full width.

### Is Mercado Pago compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Mercado Pago code of its own, so the compatibility code works the same with PRO.

### Does Fluid Checkout update the checkout when I switch browser tabs with Mercado Pago active?

By default, the checkout updates when the tab is hidden or shown again. When Mercado Pago payments for WooCommerce is active, the compatibility code turns these updates off.

### How do the Mercado Pago payment panels look in the Payment step?

The compatibility styles remove the padding and the background from the Mercado Pago payment panels. They also make the payment iframes full width.

### Are there any Fluid Checkout settings for Mercado Pago?

No. There are no Fluid Checkout settings specific to Mercado Pago. The compatibility code applies on its own when Mercado Pago payments for WooCommerce is active.
