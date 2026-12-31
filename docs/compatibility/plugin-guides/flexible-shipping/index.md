---
title: "Flexible Shipping Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Flexible Shipping by WP Desk. See how shipping method descriptions appear in the list and in the shipping review."
sidebar_label: "Flexible Shipping"
slug: /plugins/flexible-shipping
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "How are Flexible Shipping descriptions displayed at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The compatibility code prints each description in Lite's format for shipping descriptions. It also adds the chosen method's description to the shipping method review."
      }
    },
    {
      "@type": "Question",
      "name": "Is Flexible Shipping compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite since 1.5.2, for Flexible Shipping. Fluid Checkout PRO includes all Lite features and adds no code of its own for Flexible Shipping."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code change shipping rates?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It does not change shipping calculations, rates or which methods are offered."
      }
    },
    {
      "@type": "Question",
      "name": "Which field holds the shipping description?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Flexible Shipping's \"Method Description\" field holds the text. If there is no description, no description text is printed."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on this compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Flexible Shipping is active."
      }
    },
    {
      "@type": "Question",
      "name": "Are Flexible Shipping method logos shown at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The compatibility code replaces Flexible Shipping's output, which shows both the description and the \"Method Logo\", and prints only the description. Check any method logos on a staging site before going live."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Flexible Shipping

Fluid Checkout has compatibility code for Flexible Shipping by WP Desk, available since Lite 1.5.2. Fluid Checkout shows Flexible Shipping method descriptions in the same format as its own shipping descriptions and repeats the chosen description in the shipping method review. Fluid Checkout PRO includes the same compatibility code and adds no Flexible Shipping code of its own.

We recommend that you check the shipping method descriptions on a staging site before going live.

## Compatibility with Flexible Shipping

- Shipping method list: Lite replaces the description output of Flexible Shipping and prints each description in Lite's format for shipping descriptions.
- Shipping method review: Lite adds the description of each package's chosen shipping method to the review text for the chosen shipping method.
- Empty descriptions: if a shipping method has no description, no description text is printed.
- Shipping rates: the compatibility code does not change shipping calculations, rates or which methods are offered.
- Loading: the compatibility code loads automatically when Flexible Shipping is active.

The description output in the shipping method list applies to the shipping method IDs `flexible_shipping` and `flexible_shipping_single`.

![Checkout with two shipping methods showing their descriptions.](./img/flexible-shipping-method-descriptions.webp)

![Completed shipping method selection showing the chosen method's description.](./img/flexible-shipping-method-review.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Shipping method descriptions in the checkout format | Yes, since 1.5.2 | Included from Lite |
| Chosen description in the shipping method review | Yes | Included from Lite |
| Changes to shipping calculations or rates | None | None |
| Additional compatibility code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off.

Enter the text for each shipping method in Flexible Shipping's "Method Description" field. This field controls the method description that customers see during checkout.

## Known issues

- Method logos: the compatibility code replaces Flexible Shipping's output, which shows both the description and the "Method Logo", and prints only the description. Check any method logos on a staging site before going live.
- Other shipping methods: while Flexible Shipping is active, the compatibility code also removes Lite's generic shipping description and delivery time output, which can affect other shipping methods. Descriptions that other plugins add through the same filter remain. Check your other shipping methods on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `flexible-shipping` .

For other compatible plugins, see the [plugin compatibility list](https://docs.fluidcheckout.com/compatibility/plugins/).

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### How are Flexible Shipping descriptions displayed at checkout?

The compatibility code prints each description in Lite's format for shipping descriptions. It also adds the chosen method's description to the shipping method review.

### Is Flexible Shipping compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite since 1.5.2, for Flexible Shipping. Fluid Checkout PRO includes all Lite features and adds no code of its own for Flexible Shipping.

### Does the compatibility code change shipping rates?

No. It does not change shipping calculations, rates or which methods are offered.

### Which field holds the shipping description?

Flexible Shipping's "Method Description" field holds the text. If there is no description, no description text is printed.

### Do I need to turn on this compatibility code?

No. It loads automatically when Flexible Shipping is active.

### Are Flexible Shipping method logos shown at checkout?

The compatibility code replaces Flexible Shipping's output, which shows both the description and the "Method Logo", and prints only the description. Check any method logos on a staging site before going live.
