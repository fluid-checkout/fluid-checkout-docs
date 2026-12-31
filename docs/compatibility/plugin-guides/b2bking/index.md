---
title: "B2BKing Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for B2BKing. See how PRO refreshes B2BKing's minimum and maximum order notices on the cart and at checkout."
sidebar_label: "B2BKing"
slug: /plugins/b2bking
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for B2BKing?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, it refreshes B2BKing's minimum and maximum order notices when the cart or checkout updates. On the PRO cart page, the proceed to checkout action follows B2BKing's restrictions."
      }
    },
    {
      "@type": "Question",
      "name": "Is B2BKing compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It requires Fluid Checkout PRO and is available since PRO 4.0.6. Fluid Checkout Lite has no compatibility code for B2BKing."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code change B2BKing rules or prices?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It does not change B2BKing rules, prices or customer groups. It changes where the notices are displayed and keeps them up to date. On the PRO cart page, it also hides the proceed to checkout action if B2BKing has removed WooCommerce's proceed to checkout button."
      }
    },
    {
      "@type": "Question",
      "name": "Does this page cover the free B2BKing edition?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "This page covers B2BKing in the plugin folder b2bking. The free B2BKing edition uses a different plugin folder, which does not load this compatibility code."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the B2BKing compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when B2BKing is active and PRO is installed."
      }
    },
    {
      "@type": "Question",
      "name": "Does B2BKing still check the order when the customer submits it?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. B2BKing's check when the order is submitted remains in place. The compatibility code does not remove it. The compatibility code also does not change B2BKing rules, prices or customer groups."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with B2BKing

Fluid Checkout PRO has compatibility code for B2BKing by WebWizards, available since PRO 4.0.6. Fluid Checkout PRO refreshes B2BKing's minimum and maximum order notices when the cart or checkout updates. On the PRO cart page, the proceed to checkout action follows B2BKing's restrictions. Fluid Checkout Lite has no compatibility code for B2BKing.

We recommend that you check the B2BKing order notices on a staging site before going live.

## Compatibility with B2BKing

This compatibility code requires PRO. It loads automatically when B2BKing is active.

- Minimum and maximum order notices: at checkout, PRO moves B2BKing's dynamic minimum and maximum order amount notices into a dedicated area before the checkout form, and refreshes that area when the checkout updates.
- Cart notices: when the PRO cart page is enabled, PRO does the same on the cart page and refreshes the notices when the cart updates.
- Proceed to checkout button: on the PRO cart page, PRO hides its proceed to checkout action if B2BKing has removed WooCommerce's proceed to checkout button. It refreshes the checkout button and cart actions when the cart updates.
- B2BKing rules and prices: the compatibility code does not change B2BKing rules, prices or customer groups. It changes where the notices are displayed and keeps them up to date. On the PRO cart page, it also hides the proceed to checkout action if B2BKing has removed WooCommerce's proceed to checkout button.

This page covers B2BKing in the plugin folder `b2bking`. The free B2BKing edition uses a different plugin folder.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guide: [YITH WooCommerce Cart Messages](https://docs.fluidcheckout.com/compatibility/plugins/yith-cart-messages/).

![PRO checkout with a B2BKing minimum order notice.](./img/b2bking-checkout-notice.webp)

![PRO cart page with a B2BKing minimum order notice.](./img/b2bking-cart-notice.webp)

![PRO cart page after the customer reaches the minimum order amount.](./img/b2bking-cart-minimum-reached.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for B2BKing | None | Yes, since 4.0.6 |
| Minimum and maximum order notices refreshed at checkout | No dedicated code | Yes |
| Cart notices and proceed to checkout action on the PRO cart page | No dedicated code | Yes, when the PRO cart page is enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when B2BKing is active and PRO is installed.

The cart page changes require the PRO cart page. In WP Admin > Fluid Checkout > Settings, under "Cart" > "Cart optimizations", the setting "Enable cart page optimizations" is on by default.

B2BKing's minimum and maximum order rules are set in B2BKing.

## Known issues

- Lite: Lite has no compatibility code for B2BKing.
- Quantity rules: only the dynamic minimum and maximum order amount notices are handled. B2BKing's minimum and maximum quantity rules are not moved.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `b2bking`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for B2BKing?

With PRO, it refreshes B2BKing's minimum and maximum order notices when the cart or checkout updates. On the PRO cart page, the proceed to checkout action follows B2BKing's restrictions.

### Is B2BKing compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 4.0.6. Fluid Checkout Lite has no compatibility code for B2BKing.

### Does the compatibility code change B2BKing rules or prices?

No. It does not change B2BKing rules, prices or customer groups. It changes where the notices are displayed and keeps them up to date. On the PRO cart page, it also hides the proceed to checkout action if B2BKing has removed WooCommerce's proceed to checkout button.

### Does this page cover the free B2BKing edition?

This page covers B2BKing in the plugin folder b2bking. The free B2BKing edition uses a different plugin folder, which does not load this compatibility code.

### Do I need to turn on the B2BKing compatibility code?

No. It loads automatically when B2BKing is active and PRO is installed.

### Does B2BKing still check the order when the customer submits it?

Yes. B2BKing's check when the order is submitted remains in place. The compatibility code does not remove it. The compatibility code also does not change B2BKing rules, prices or customer groups.
