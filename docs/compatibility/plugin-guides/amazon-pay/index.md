---
title: "WooCommerce Amazon Pay Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WooCommerce Amazon Pay. See how Lite sets up the checkout, and how PRO adapts the checkout for logged-in customers."
sidebar_label: "WooCommerce Amazon Pay"
slug: /plugins/amazon-pay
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
        "name": "Is compatibility with WooCommerce Amazon Pay included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for WooCommerce Amazon Pay since Lite 1.4.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WooCommerce Amazon Pay since PRO 1.3.0."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when WooCommerce Amazon Pay is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show the payment message with the express checkout button?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Set WP Admin > Fluid Checkout > Settings > \"Integrations\" > \"WooCommerce Amazon Pay\" > \"Amazon Pay\" to \"Button and message\". The default is \"Only button\". The setting \"Enable the express checkout section\" under \"Express checkout\" is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are billing address changes available after logging in with Amazon?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. PRO turns off its billing address changes while the customer is logged in with Amazon. Data from Amazon takes priority over saved checkout field values."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover Amazon Payment Services?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. WooCommerce Amazon Pay is a different plugin from Amazon Payment Services. This compatibility code loads when the active plugin is in the folder woocommerce-gateway-amazon-payments-advanced."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Amazon Pay

Fluid Checkout has compatibility code for WooCommerce Amazon Pay, available since Lite 1.4.2. Fluid Checkout PRO can show the Amazon Pay button in the express checkout section and adapts the checkout for customers logged in with Amazon. The PRO express checkout section is off by default.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when WooCommerce Amazon Pay is active. The plugin folder must keep its original name, `woocommerce-gateway-amazon-payments-advanced`. There is no admin setting that turns this compatibility on or off.

Checkout setup (Lite): Lite removes Amazon Pay's checkout initialization from its original place and runs it directly. This applies to both the current and the legacy versions of the Amazon Pay gateway.

Admin preview (Lite): Lite allows the admin preview to connect to three payment service addresses used by Amazon Pay.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout initialization and admin preview | Yes | Same, PRO includes all Lite features |
| Express checkout button | No dedicated compatibility code | The PRO express checkout section is off by default. When it is on, PRO shows the payment button or the button and a message, according to the "Amazon Pay" setting |
| Checkout after login with Amazon | No dedicated compatibility code | Rearranges the checkout and shows the customer's Amazon account, address and payment controls |

## Express checkout and checkout after login in PRO

The PRO express checkout section is off by default. When it is on, PRO removes Amazon Pay's original message before the checkout form. For customers who are not logged in with Amazon, PRO then shows only the Amazon Pay button, or shows the Amazon Pay button and message, according to the "Amazon Pay" setting. This setting changes what is displayed. It does not turn the payment method on or off.

When the customer is logged in with Amazon, PRO rearranges the checkout:

- Moves payment into the contact section
- Adds an "Additional information" section for shipping methods, gift options, order notes and account registration
- Places each address in the contact section, or in "Additional information" if additional address fields are needed

PRO replaces the login prompt with the customer's Amazon account information. Data from Amazon takes priority over saved checkout field values, and PRO shows Amazon address and payment controls. PRO treats billing and shipping addresses as different.

While the customer is logged in with Amazon, PRO also keeps Amazon Pay from moving the billing, account, shipping and order notes fields.

## Recommended settings

The compatibility code loads automatically. The following PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Express checkout" > "Express checkout" | "Enable the express checkout section" | Off |
| "Integrations" > "WooCommerce Amazon Pay" | "Amazon Pay" | "Only button" |

The "Amazon Pay" setting has two options, "Only button" and "Button and message".

![Integrations settings showing the display options for the payment button.](./img/pro-integration-settings.webp)

Before going live: on a staging site, place test orders with WooCommerce Amazon Pay. Check the checkout as a customer who has not logged in with Amazon, with and without the PRO express checkout section, and as a customer logged in with Amazon. The PRO express checkout section is off by default. Check the addresses, payment and "Additional information" section, then check the resulting orders. Also confirm the Amazon Pay settings on the live site before you accept live orders.

## Known issues

- Features unavailable after login: while the customer is logged in with Amazon, PRO turns off its Google address autocomplete, Brasil API address autocomplete, billing address changes and Address book. Check addresses and the address autocomplete on a staging site before going live.
- Requirements: the PRO compatibility code for this plugin runs only with Fluid Checkout Lite 2.0.0 or later. Check the plugin versions and the checkout on a staging site before going live.
- Subscriptions: there is no compatibility code specific to WooCommerce Subscriptions for WooCommerce Amazon Pay. If you sell subscriptions, check a subscription checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with WooCommerce Amazon Pay included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for WooCommerce Amazon Pay since Lite 1.4.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for WooCommerce Amazon Pay since PRO 1.3.0.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when WooCommerce Amazon Pay is active in its original folder. There is no admin setting that turns it on or off.

### How do I show the payment message with the express checkout button?

Set WP Admin > Fluid Checkout > Settings > "Integrations" > "WooCommerce Amazon Pay" > "Amazon Pay" to "Button and message". The default is "Only button". The setting "Enable the express checkout section" under "Express checkout" is off by default.

### Are billing address changes available after logging in with Amazon?

No. PRO turns off its billing address changes while the customer is logged in with Amazon. Data from Amazon takes priority over saved checkout field values.

### Does this compatibility code cover Amazon Payment Services?

No. WooCommerce Amazon Pay is a different plugin from Amazon Payment Services. This compatibility code loads when the active plugin is in the folder woocommerce-gateway-amazon-payments-advanced.
