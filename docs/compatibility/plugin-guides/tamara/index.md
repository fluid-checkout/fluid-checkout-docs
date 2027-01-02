---
title: "Tamara Checkout Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Tamara Checkout by Tamara Solution. See how Lite adjusts the Tamara payment icon and PRO changes the order status bar."
sidebar_label: "Tamara Checkout"
slug: /plugins/tamara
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
        "name": "Is Tamara Checkout compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 4.0.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.0.5."
        }
      },
      {
        "@type": "Question",
        "name": "What happens to the Tamara payment method icon?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite shows Tamara's own icon and removes its side margin in the payment methods list. PRO includes the same changes."
        }
      },
      {
        "@type": "Question",
        "name": "Does the PRO order received page show the Tamara message?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. In version 5.1.1, for Tamara orders, the Tamara notice on the PRO order received page is empty when \"Enable thank you page and order details optimizations\" is enabled. This setting is on by default. The Tamara message and the \"View Your Orders\" link are missing, and so is the \"Go to Tamara and pay\" link for pending orders that Tamara has not authorized."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_enable_compat_plugin_tamara-checkout controls the Lite compatibility code, and fc_pro_enable_compat_plugin_tamara-checkout controls the PRO compatibility code. Both are enabled by default."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Tamara Checkout compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Tamara Checkout is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Tamara Checkout

Fluid Checkout has compatibility code for Tamara Checkout by Tamara Solution, available since Lite 4.0.5. Fluid Checkout adjusts the Tamara Checkout payment method icon at checkout. Fluid Checkout PRO leaves Tamara's order statuses out of the order status bar.

We recommend that you check the Tamara payment method and place a test order with Tamara in sandbox or test mode on a staging site before going live. Check the resulting order and the order received page. Before handover, switch the live site to the client's live Tamara settings. With PRO, tell the client that the Tamara notice is empty on the order received page while order received optimizations are enabled. This setting is on by default.

## Compatibility with Tamara Checkout

The compatibility code loads automatically when Tamara Checkout is active. The plugin folder must keep its original name, `tamara-checkout`.

- Payment method icon: Lite shows Tamara's own icon for Tamara payment methods.
- Icon spacing: Lite removes the side margin of the Tamara icon in the payment methods list.
- PRO order status bar: PRO leaves these Tamara order statuses out of the order status bar:
  - Tamara Payment Cancelled
  - Tamara Payment Failed
  - Tamara Capture Failed
  - Tamara Authorise Success
  - Tamara Authorise Failed
  - Tamara Order Cancelled
  - Tamara Payment Capture
- PRO order received page: when "Enable thank you page and order details optimizations" is enabled, PRO removes Tamara's original order received text. In version 5.1.1, the Tamara notice is empty, as described under Known issues. This setting is on by default.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Tamara Checkout | Yes, since 4.0.5 | Included from Lite; additional PRO code since 3.0.5 |
| Payment method icon | Yes | Included from Lite |
| Icon spacing | Yes | Included from Lite |
| Order status bar | No change | Leaves seven Tamara order statuses out of the order status bar |
| Order received page | No change | Tamara notice is empty in version 5.1.1 when order received optimizations are enabled, which is on by default |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Tamara Checkout is active.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

- PRO "Order received" > "Order details optimizations" > "Enable thank you page and order details optimizations": on by default. Controls the PRO change to Tamara's text on the order received page.

## Known issues

- Empty order received notice: in version 5.1.1, for Tamara orders, the Tamara notice on the PRO order received page is empty when "Enable thank you page and order details optimizations" is enabled. This setting is on by default. The Tamara message and the "View Your Orders" link are missing, and so is the "Go to Tamara and pay" link for pending orders that Tamara has not authorized. Check the order received page with a Tamara order on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Tamara Checkout compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 4.0.5. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 3.0.5.

### What happens to the Tamara payment method icon?

Lite shows Tamara's own icon and removes its side margin in the payment methods list. PRO includes the same changes.

### Does the PRO order received page show the Tamara message?

No. In version 5.1.1, for Tamara orders, the Tamara notice on the PRO order received page is empty when "Enable thank you page and order details optimizations" is enabled. This setting is on by default. The Tamara message and the "View Your Orders" link are missing, and so is the "Go to Tamara and pay" link for pending orders that Tamara has not authorized.

### Can a developer turn off the compatibility code?

Yes. The developer filter fc_enable_compat_plugin_tamara-checkout controls the Lite compatibility code, and fc_pro_enable_compat_plugin_tamara-checkout controls the PRO compatibility code. Both are enabled by default.

### Do I need to turn on the Tamara Checkout compatibility code?

No. It loads automatically when Tamara Checkout is active.
