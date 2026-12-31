---
title: "German Market Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for German Market. See the place order button position, the legal checkboxes, and the Lite and PRO details."
sidebar_label: "German Market"
slug: /plugins/german-market
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with German Market?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for German Market. When German Market is active, the code sets the place order position to \"Below the order summary\". It also keeps the place order button HTML. If the German Market option \"Show Checkout Boxes before Order Summary on Checkout Page\" is on, it moves the German Market checkboxes so they show before the order review."
      }
    },
    {
      "@type": "Question",
      "name": "Where are the German Market legal checkboxes shown?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "If the German Market option \"Show Checkout Boxes before Order Summary on Checkout Page\" is on, Lite moves the German Market checkboxes so they show before the order review. When that option is off, German Market prints the checkboxes inside the order summary, after the order review table and before the place order section, with German Market's second checkout page off and \"Deactivate German Market Hooks\" off."
      }
    },
    {
      "@type": "Question",
      "name": "Why is the place order position setting disabled with German Market?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When German Market is active, the place order position is always \"Below the order summary\". The setting is disabled and shows an explanation. The default position without German Market is \"Below the payment section\"."
      }
    },
    {
      "@type": "Question",
      "name": "Is the German Market compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in Lite. PRO uses the same Lite code and has no German Market compatibility file of its own."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout also have compatibility code for WooCommerce Germanized?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Fluid Checkout has separate compatibility code for WooCommerce Germanized. See Compatibility with plugin WooCommerce Germanized."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with German Market for WooCommerce

Fluid Checkout has compatibility code for German Market. When German Market is active, the code sets the place order position to "Below the order summary". It also keeps the place order button HTML. If the German Market option "Show Checkout Boxes before Order Summary on Checkout Page" is on, it moves the German Market checkboxes so they show before the order review.

We recommend that you check the place order button and the German Market checkboxes on a staging site before going live.

## Compatibility with German Market for WooCommerce

- Place order position: when German Market is active, Lite sets the place order position to "Below the order summary". The default position is "Below the payment section".
- Settings screen: while this applies, the place order position setting is disabled. It shows a note that the place order position is always set to "Below the order summary" when using German Market, because that plugin requires the place order button and legal checkboxes to be displayed below the order summary.
- Place order button HTML: Lite restores the place order button HTML in the Fluid Checkout position. When the German Market second checkout page is on, Lite also removes the German Market reprint of the button.
- Legal checkboxes: if the German Market option "Show Checkout Boxes before Order Summary on Checkout Page" is on, Lite moves the German Market checkboxes so they show before the order review. When that option is off, German Market prints the checkboxes inside the order summary, after the order review table and before the place order section, with German Market's second checkout page off and "Deactivate German Market Hooks" off.
- Styles: the checkout gets a body class for the German Market button placement, and compatibility styles adjust the spacing of the place order section and the order summary.

The compatibility code loads only when German Market is active.

![Checkout with the German Market legal checkboxes in the order summary and the place order button below the order summary.](./img/german-market-checkout-place-order-below-order-summary.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Place order position set to "Below the order summary" | Yes, when German Market is active | Same, from Lite code |
| Place order button HTML | Kept in the Fluid Checkout position | Same |
| Legal checkboxes | Moved before the order review when the German Market option "Show Checkout Boxes before Order Summary on Checkout Page" is on. When it is off, printed in the order summary, after the order review table and before the place order section, with German Market's second checkout page off and "Deactivate German Market Hooks" off | Same |
| German Market compatibility file in PRO | Not applicable | None. PRO uses the Lite code |

## Recommended settings

There is no setting to change for the place order position. While German Market is active, the position is always "Below the order summary", and the setting is disabled.

![Fluid Checkout settings with the place order position disabled and the German Market explanation.](./img/german-market-place-order-position-setting.webp)

## Known issues

- Tax labels, price per unit, shipping time notices, and SEPA or invoice gateways from German Market: Fluid Checkout has no specific code for them, and their behaviour is not confirmed.

## Frequently asked questions

### Is Fluid Checkout compatible with German Market?

Fluid Checkout has compatibility code for German Market. When German Market is active, the code sets the place order position to "Below the order summary". It also keeps the place order button HTML. If the German Market option "Show Checkout Boxes before Order Summary on Checkout Page" is on, it moves the German Market checkboxes so they show before the order review.

### Where are the German Market legal checkboxes shown?

If the German Market option "Show Checkout Boxes before Order Summary on Checkout Page" is on, Lite moves the German Market checkboxes so they show before the order review. When that option is off, German Market prints the checkboxes inside the order summary, after the order review table and before the place order section, with German Market's second checkout page off and "Deactivate German Market Hooks" off.

### Why is the place order position setting disabled with German Market?

When German Market is active, the place order position is always "Below the order summary". The setting is disabled and shows an explanation. The default position without German Market is "Below the payment section".

### Is the German Market compatibility code in Lite or PRO?

It is in Lite. PRO uses the same Lite code and has no German Market compatibility file of its own.

### Does Fluid Checkout also have compatibility code for WooCommerce Germanized?

Yes. Fluid Checkout has separate compatibility code for WooCommerce Germanized. See [Compatibility with plugin WooCommerce Germanized](https://docs.fluidcheckout.com/compatibility/plugins/germanized/).
