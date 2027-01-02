---
title: "ThemeHigh PayPal Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Payment Gateway of PayPal for WooCommerce by ThemeHigh. See where the PayPal buttons appear at checkout."
sidebar_label: "ThemeHigh PayPal"
slug: /plugins/themehigh-paypal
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
        "name": "What does the compatibility code do for Payment Gateway of PayPal for WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite shows the PayPal smart buttons in the place order area at checkout. PRO moves the PayPal buttons to the express checkout section when that section is enabled, and pauses cart updates while a PayPal order is created on the cart page. The PRO express checkout section is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Is Payment Gateway of PayPal for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 2.3.1. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6."
        }
      },
      {
        "@type": "Question",
        "name": "Where do the PayPal buttons appear when Smart Button is disabled?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite leaves the PayPal plugin's own placement unchanged, before the checkout form. When the PRO express checkout section is enabled, PRO moves these buttons to that section. The PRO express checkout section is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code work with Payment Plugins for PayPal WooCommerce?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. This compatibility code is for the PayPal plugin by ThemeHigh. Payment Plugins for PayPal WooCommerce is a separate plugin from a different developer."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Payment Gateway of PayPal for WooCommerce compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Payment Gateway of PayPal for WooCommerce is active."
        }
      },
      {
        "@type": "Question",
        "name": "Since which version does Lite move the PayPal buttons?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Moving the PayPal buttons was added in Lite 3.1.7. The earlier compatibility code, added in Lite 2.3.1, only handled PayPal return requests."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Payment Gateway of PayPal for WooCommerce

Fluid Checkout has compatibility code for Payment Gateway of PayPal for WooCommerce by ThemeHigh, available since Lite 2.3.1. Fluid Checkout shows the PayPal smart buttons in its place order area at checkout. Fluid Checkout PRO adds its own compatibility code since PRO 2.1.6.

We recommend that you save the PayPal plugin's settings once and complete a PayPal order in the PayPal sandbox on a staging site before going live. Check where the PayPal buttons appear at checkout and, with PRO, on the cart page and in the express checkout section if you enable it. The PRO express checkout section is off by default. Also cancel a PayPal payment and check that you can return to the checkout. Before going live, confirm that the live site uses your live PayPal settings.

## Compatibility with Payment Gateway of PayPal for WooCommerce

The compatibility code loads automatically when Payment Gateway of PayPal for WooCommerce is active.

- PayPal smart buttons: when the PayPal plugin's "Smart Button" option is enabled, Lite moves the PayPal buttons from the order review to the place order area.
- PayPal buttons in the sidebar: Lite shows these buttons in the sidebar only when the place order button is below the order summary.
- Other PayPal express buttons: when "Smart Button" is disabled, the PayPal plugin itself shows its buttons before the checkout form. Lite leaves this placement unchanged.
- Returning from PayPal: Lite treats the PayPal plugin's return requests as checkout updates, so its checkout compatibility applies to them.
- Description text: Lite centers the PayPal plugin's description text at checkout.
- PRO express checkout: when the PRO express checkout section is enabled, PRO moves the PayPal buttons to that section and hides the description text there. The PRO express checkout section is off by default.
- PRO cart page: when cart page optimizations are enabled, PRO pauses cart updates while a PayPal order is created. It allows updates again after approval, an error or cancellation, and hides the PayPal plugin's loading indicator when showing the buttons.

Payment Plugins for PayPal WooCommerce is a separate plugin from a different developer, with its own guide: [Payment Plugins for PayPal WooCommerce compatibility](https://docs.fluidcheckout.com/compatibility/plugins/payment-plugins-paypal/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Payment Gateway of PayPal for WooCommerce | Yes, since 2.3.1 | Included from Lite; additional PRO code since 2.1.6 |
| PayPal smart buttons in the place order area | Yes, since 3.1.7, with Smart Button enabled | Included from Lite |
| PayPal buttons in the PRO express checkout section | No dedicated compatibility code | Yes, when the express checkout section is enabled; this section is off by default |
| Changes to PayPal buttons on the PRO cart page | No dedicated compatibility code | Yes, when cart page optimizations are enabled |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Payment Gateway of PayPal for WooCommerce is active.

In WP Admin > Fluid Checkout > Settings:

- PRO "Express checkout" > "Enable the express checkout section": off by default.
- PRO "Cart" > "Cart optimizations" > "Enable cart page optimizations": on by default.

The PayPal plugin has the setting "Smart Button".

## Known issues

- PayPal settings not saved: in version 5.1.1, on PHP 8, a fatal error occurs when the PayPal plugin's settings have never been saved. In both Lite and PRO, this affects every page, whether or not the PRO express checkout section is on. Save the PayPal plugin's settings once and check the site on a staging site.
- Other editions: the compatibility code loads only for this PayPal plugin's folder. Other editions from the same developer that use a different folder do not load it.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `express-checkout-paypal-payment-gateway-for-woocommerce`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Payment Gateway of PayPal for WooCommerce?

Lite shows the PayPal smart buttons in the place order area at checkout. PRO moves the PayPal buttons to the express checkout section when that section is enabled, and pauses cart updates while a PayPal order is created on the cart page. The PRO express checkout section is off by default.

### Is Payment Gateway of PayPal for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 2.3.1. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.6.

### Where do the PayPal buttons appear when Smart Button is disabled?

Lite leaves the PayPal plugin's own placement unchanged, before the checkout form. When the PRO express checkout section is enabled, PRO moves these buttons to that section. The PRO express checkout section is off by default.

### Does this compatibility code work with Payment Plugins for PayPal WooCommerce?

No. This compatibility code is for the PayPal plugin by ThemeHigh. Payment Plugins for PayPal WooCommerce is a separate plugin from a different developer.

### Do I need to turn on the Payment Gateway of PayPal for WooCommerce compatibility code?

No. It loads automatically when Payment Gateway of PayPal for WooCommerce is active.

### Since which version does Lite move the PayPal buttons?

Moving the PayPal buttons was added in Lite 3.1.7. The earlier compatibility code, added in Lite 2.3.1, only handled PayPal return requests.
