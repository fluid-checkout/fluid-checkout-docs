---
title: "Acowebs Dynamic Pricing Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Acowebs WooCommerce Dynamic Pricing. See how Lite handles coupons and discounts, and what PRO changes on the cart."
sidebar_label: "Acowebs Dynamic Pricing"
slug: /plugins/aco-dynamic-pricing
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
        "name": "What does the compatibility code do for Acowebs WooCommerce Dynamic Pricing?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "When the Acowebs setting to disable pricing rules is enabled, Lite removes the Acowebs discount coupon if it is applied together with another coupon."
        }
      },
      {
        "@type": "Question",
        "name": "Is Acowebs WooCommerce Dynamic Pricing compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.1.7. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code cover the Pro edition of Acowebs WooCommerce Dynamic Pricing?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Acowebs WooCommerce Dynamic Pricing and Acowebs WooCommerce Dynamic Pricing Pro are both covered."
        }
      },
      {
        "@type": "Question",
        "name": "Does the customer see a notice when the Acowebs discount coupon is removed?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. Lite removes the Acowebs discount coupon without adding a cart notice."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Acowebs WooCommerce Dynamic Pricing compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Acowebs WooCommerce Dynamic Pricing or Acowebs WooCommerce Dynamic Pricing Pro is active."
        }
      },
      {
        "@type": "Question",
        "name": "How does the compatibility code recognize the Acowebs discount coupon?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It uses the Acowebs discount label to identify the Acowebs discount coupon, with \"Discount\" as the fallback."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Acowebs WooCommerce Dynamic Pricing

Fluid Checkout has compatibility code for Acowebs WooCommerce Dynamic Pricing by Acowebs and its Pro edition, available since Lite 3.1.7. Fluid Checkout removes the Acowebs discount coupon when it is applied together with another coupon and Acowebs is set to disable pricing rules. Fluid Checkout PRO adds its own compatibility code since PRO 2.1.6.

We recommend that you check your coupons and discounts on the cart and at checkout on a staging site before going live. Use your site's Acowebs setting "Disable Pricing Rules if normal Coupon is applied", and check the totals with only the Acowebs discount, with only a normal coupon, and with both coupons applied in either order.

## Compatibility with Acowebs WooCommerce Dynamic Pricing

The compatibility code loads automatically when Acowebs WooCommerce Dynamic Pricing or Acowebs WooCommerce Dynamic Pricing Pro is active.

- Coupons and dynamic discounts: when the Acowebs setting "Disable Pricing Rules if normal Coupon is applied" is enabled, Lite removes the Acowebs discount coupon before cart totals are calculated if at least two coupons are applied and one of them is the Acowebs discount coupon. This happens whenever the cart calculates totals.
- Coupon removal notice: Lite removes this discount coupon without adding a cart notice.
- Acowebs Pro edition: the same compatibility applies to Acowebs WooCommerce Dynamic Pricing Pro, in both Lite and PRO.
- PRO cart page: the Acowebs saved amount message appears inside the cart items section, below the cart items and above the discount and coupon rows, where Acowebs places it.

Price Based on Country is a separate plugin with its own guide: [Price Based on Country compatibility](https://docs.fluidcheckout.com/compatibility/plugins/price-based-on-country/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with a normal coupon applied and the Acowebs setting to disable pricing rules enabled.](./img/aco-dynamic-pricing-checkout.webp)

![PRO cart page with the Acowebs saved amount message below the cart item.](./img/aco-dynamic-pricing-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Acowebs WooCommerce Dynamic Pricing | Yes, since 3.1.7 | Included from Lite; additional PRO code since 2.1.6 |
| Coupons and dynamic discounts | Yes | Included from Lite |
| Saved amount message on the PRO cart page | No dedicated compatibility code | Shown below the cart items, where Acowebs places it. |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Acowebs WooCommerce Dynamic Pricing or Acowebs WooCommerce Dynamic Pricing Pro is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.

Acowebs has the setting "Disable Pricing Rules if normal Coupon is applied".

## Known issues

- Single coupon: if only one coupon is applied, or none, Lite leaves the coupons unchanged, even if that single coupon is a normal coupon.
- Plugin folder: the compatibility code loads only when the plugin folder keeps one of its original names, `aco-woo-dynamic-pricing` or `aco-woo-dynamic-pricing-pro`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Acowebs WooCommerce Dynamic Pricing?

When the Acowebs setting to disable pricing rules is enabled, Lite removes the Acowebs discount coupon if it is applied together with another coupon.

### Is Acowebs WooCommerce Dynamic Pricing compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.1.7. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6.

### Does the compatibility code cover the Pro edition of Acowebs WooCommerce Dynamic Pricing?

Yes. Acowebs WooCommerce Dynamic Pricing and Acowebs WooCommerce Dynamic Pricing Pro are both covered.

### Does the customer see a notice when the Acowebs discount coupon is removed?

No. Lite removes the Acowebs discount coupon without adding a cart notice.

### Do I need to turn on the Acowebs WooCommerce Dynamic Pricing compatibility code?

No. It loads automatically when Acowebs WooCommerce Dynamic Pricing or Acowebs WooCommerce Dynamic Pricing Pro is active.

### How does the compatibility code recognize the Acowebs discount coupon?

It uses the Acowebs discount label to identify the Acowebs discount coupon, with "Discount" as the fallback.
