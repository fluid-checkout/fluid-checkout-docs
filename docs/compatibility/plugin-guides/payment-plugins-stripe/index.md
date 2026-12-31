---
title: "Payment Plugins for Stripe WooCommerce Compatibility"
description: "Fluid Checkout has compatibility styles for Payment Plugins for Stripe WooCommerce, and Fluid Checkout PRO adds integration with its express checkout."
sidebar_label: "Payment Plugins for Stripe"
slug: /plugins/payment-plugins-stripe
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Payment Plugins for Stripe?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite adds styles for the gateway's payment methods and place order area. PRO adds integration that moves the gateway's express banner into the express checkout section when that section is enabled."
      }
    },
    {
      "@type": "Question",
      "name": "Is this compatibility code included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes compatibility styles for Payment Plugins for Stripe WooCommerce since 1.2.4. Fluid Checkout PRO includes those styles and adds the express checkout integration."
      }
    },
    {
      "@type": "Question",
      "name": "How do I show the Stripe express buttons in the express checkout section?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, select \"Enable the express checkout section\" under \"Express checkout\". Express checkout is off by default. In the gateway, check that \"Express Checkout\" is selected under \"Payment Sections\" for the payment methods you want to offer."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code add payment methods?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The gateway provides the payment methods and buttons."
      }
    },
    {
      "@type": "Question",
      "name": "Are express buttons on the cart and product pages moved?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. PRO moves only the checkout banner. Buttons on the product, cart and mini-cart pages stay where they are."
      }
    },
    {
      "@type": "Question",
      "name": "Are additional required fields still required when a customer pays with Stripe express checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, when \"Express checkout\" is enabled, the compatibility code recognizes the gateway's express checkout requests. If \"Required fields\" is also enabled, additional required fields become optional. Core billing, shipping and account fields keep their existing requirements. \"Ignore additional checkout required fields when paying with a compatible express checkout payment gateway\" is on by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Payment Plugins for Stripe WooCommerce

Fluid Checkout has compatibility styles for Payment Plugins for Stripe WooCommerce. Fluid Checkout PRO moves the express checkout buttons from Payment Plugins for Stripe WooCommerce into the express checkout section at the top of the checkout, when the PRO express checkout section is enabled. This page covers the Payment Plugins gateway, which is separate from WooCommerce Stripe Gateway.

We recommend that you check each payment method you offer on a staging site before going live.

## Compatibility with the Stripe gateway by Payment Plugins

Lite adds compatibility styles for this gateway:

- Payment methods: the styles remove padding and margin from empty payment boxes for several payment methods, including Apple Pay and Google Pay. They give the iDEAL bank dropdown a white background and position the Stripe Link icon.
- Place order area: when Google Pay, Apple Pay, the Stripe payment request method or PayPal is selected, the styles hide the place order section in the order summary sidebar, because those methods provide their own buttons.
- Payment request container: the styles make it full width at checkout.

The gateway provides the payment methods and buttons. The compatibility code does not add payment methods.

![PRO checkout with the Stripe Link express checkout button of the Stripe gateway at the top.](./img/payment-plugins-stripe-express-checkout.webp)

## Express checkout with PRO

PRO adds express checkout integration for this gateway.

- Placement: when "Express checkout" is enabled and the gateway provides its express banner, PRO moves the banner into the express checkout section. It also removes the duplicate banner.
- Banner template: PRO removes the gateway's own "Express Checkout" title, boxed wrapper and "OR" divider.
- Order processing: when "Express checkout" is enabled, PRO recognizes the gateway's express checkout requests. If "Required fields" is also enabled, it makes additional required fields optional, and it keeps automatic shipping method selection enabled.
- Button layout: PRO lays out the express buttons as full-width items that wrap. With "Inline buttons", it displays them in one row on screens larger than tablet.

For more about this feature, see [Express checkout](https://fluidcheckout.com/docs/feature-express-checkout/).

![Checkout with a payment method of the Stripe gateway by Payment Plugins selected.](./img/payment-plugins-stripe-payment-method.webp)

![Mobile checkout with the Stripe gateway by Payment Plugins.](./img/payment-plugins-stripe-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Payment method styles | Yes, since 1.2.4 | Included from Lite |
| Place order styles | Yes, since 2.0.7 | Included from Lite |
| Express banner moved into the express checkout section | No | Yes, when "Express checkout" is enabled |
| Adapted express banner template | No, original gateway template | Yes |
| Express order processing | No additional code | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when the gateway is active.

The PRO express checkout settings are in "Express checkout".

- "Express checkout": enable "Enable the express checkout section" to show the express checkout section. This is off by default.
- "Inline buttons": enable "Display express checkout buttons in one line for larger screens" to show the buttons in one row on larger screens. This is off by default.
- "Required fields": "Ignore additional checkout required fields when paying with a compatible express checkout payment gateway" is on by default.

Find these settings in WP Admin > Fluid Checkout > Settings > Express checkout. In the gateway, "Payment Sections" includes an "Express Checkout" option. For Google Pay, "Express Checkout" is not among the default selections.

## Known issues

- Lite: Lite does not group this gateway's express buttons into an express checkout section.
- Express checkout off: when "Express checkout" is off, PRO leaves the banner in its original place.
- Other pages: PRO moves only the checkout banner. It does not move buttons on the product, cart or mini-cart pages.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `woo-stripe-payment` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Payment Plugins for Stripe?

Lite adds styles for the gateway's payment methods and place order area. PRO adds integration that moves the gateway's express banner into the express checkout section when that section is enabled.

### Is this compatibility code included in Fluid Checkout Lite or PRO?

Lite includes compatibility styles for Payment Plugins for Stripe WooCommerce since 1.2.4. Fluid Checkout PRO includes those styles and adds the express checkout integration.

### How do I show the Stripe express buttons in the express checkout section?

With PRO, select "Enable the express checkout section" under "Express checkout". Express checkout is off by default. In the gateway, check that "Express Checkout" is selected under "Payment Sections" for the payment methods you want to offer.

### Does the compatibility code add payment methods?

No. The gateway provides the payment methods and buttons.

### Are express buttons on the cart and product pages moved?

No. PRO moves only the checkout banner. Buttons on the product, cart and mini-cart pages stay where they are.

### Are additional required fields still required when a customer pays with Stripe express checkout?

With PRO, when "Express checkout" is enabled, the compatibility code recognizes the gateway's express checkout requests. If "Required fields" is also enabled, additional required fields become optional. Core billing, shipping and account fields keep their existing requirements. "Ignore additional checkout required fields when paying with a compatible express checkout payment gateway" is on by default.
