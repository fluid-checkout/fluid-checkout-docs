---
title: "WPLoyalty Compatibility with Fluid Checkout PRO"
description: "Fluid Checkout PRO has compatibility code for Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty. See how PRO shows earned points in the cart."
sidebar_label: "WPLoyalty"
slug: /plugins/wployalty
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
        "name": "Is Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It requires Fluid Checkout PRO and is available since PRO 2.0.5. Fluid Checkout Lite has no compatibility code for Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty."
        }
      },
      {
        "@type": "Question",
        "name": "When does PRO display the WPLoyalty earned points message?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "On the PRO cart page, when the WPLoyalty setting \"Display position of earn points cart page message\" is set to \"After Cart items [Normal Cart]\" and PRO cart page optimizations are enabled. The WPLoyalty default is \"Before Cart items [Normal Cart]\", and PRO cart page optimizations are on by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does PRO change WPLoyalty messages at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO changes only the earned points message below the cart items on the PRO cart page."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility cover WPLoyalty Pro?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. PRO uses the same compatibility code for WPLoyalty and WPLoyalty Pro. Lite has no compatibility code for either edition."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when WPLoyalty or WPLoyalty Pro is active and PRO is installed."
        }
      },
      {
        "@type": "Question",
        "name": "What does the earned points message say by default?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The default message is \"Complete your order and earn {wlr_cart_points} {wlr_points_label} for a discount on a future purchase\". Both the message text and its position come from WPLoyalty."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty

Fluid Checkout PRO has compatibility code for Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty by flycart, available since PRO 2.0.5. When WPLoyalty shows the earned points message below the cart items, PRO keeps that message as part of the cart page during cart updates. The same compatibility applies to WPLoyalty Pro. Fluid Checkout Lite has no compatibility code for Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty.

We recommend that you use a staging site to check the earned points message on the PRO cart page before going live. Use a cart that earns points, and change a cart quantity.

## Compatibility with Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty

This compatibility code requires PRO. The compatibility code loads automatically when WPLoyalty or WPLoyalty Pro is active and PRO is installed. The plugin folder must keep its original name, `wployalty` or `wp-loyalty-rules`.

- Earned points message below cart items: on the PRO cart page, PRO displays the WPLoyalty earned points message below the cart items when the WPLoyalty setting "Display position of earn points cart page message" is set to "After Cart items [Normal Cart]". The default of this WPLoyalty setting is "Before Cart items [Normal Cart]".
- Cart updates: in this position, PRO keeps the earned points message as part of the cart page, both when the page loads and when the cart updates.
- Other messages: PRO leaves the earned points message above the cart items, the checkout messages and the other WPLoyalty messages to WPLoyalty. This includes the default WPLoyalty position "Before Cart items [Normal Cart]".
- WPLoyalty Pro edition: the same compatibility applies to WPLoyalty Pro.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![WPLoyalty setting to display the earned points message after the cart items.](./img/wployalty-settings-message-position.webp)

![PRO cart page with the WPLoyalty earned points message below the cart items.](./img/wployalty-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WPLoyalty | No dedicated code | Yes, since 2.0.5 |
| Earned points message below cart items | No dedicated code | Displays the message on the PRO cart page when the message is set to appear after the cart items |
| Earned points message above cart items, checkout and other messages | No dedicated code | Left to WPLoyalty |
| WPLoyalty Pro edition | No dedicated code | Same compatibility code |

Lite has no compatibility code for this plugin. Use PRO to load this compatibility code.

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WPLoyalty or WPLoyalty Pro is active and PRO is installed.

In WP Admin > Fluid Checkout > Settings:

- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default. Required for this compatibility behavior.

WPLoyalty settings:
- "Display position of earn points cart page message": the default is "Before Cart items [Normal Cart]".

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty compatibility included in Fluid Checkout Lite or PRO?

It requires Fluid Checkout PRO and is available since PRO 2.0.5. Fluid Checkout Lite has no compatibility code for Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty.

### When does PRO display the WPLoyalty earned points message?

On the PRO cart page, when the WPLoyalty setting "Display position of earn points cart page message" is set to "After Cart items [Normal Cart]" and PRO cart page optimizations are enabled. The WPLoyalty default is "Before Cart items [Normal Cart]", and PRO cart page optimizations are on by default.

### Does PRO change WPLoyalty messages at checkout?

No. PRO changes only the earned points message below the cart items on the PRO cart page.

### Does this compatibility cover WPLoyalty Pro?

Yes. PRO uses the same compatibility code for WPLoyalty and WPLoyalty Pro. Lite has no compatibility code for either edition.

### Do I need to turn on the Loyalty Points Rewards and Referral for WooCommerce – WPLoyalty compatibility code?

No. It loads automatically when WPLoyalty or WPLoyalty Pro is active and PRO is installed.

### What does the earned points message say by default?

The default message is "Complete your order and earn `{wlr_cart_points}` `{wlr_points_label}` for a discount on a future purchase". Both the message text and its position come from WPLoyalty.
