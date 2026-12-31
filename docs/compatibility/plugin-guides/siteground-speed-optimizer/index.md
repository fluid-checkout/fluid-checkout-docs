---
title: "SiteGround Speed Optimizer Compatibility for Checkout"
description: "Fluid Checkout PRO compatibility code for SiteGround Speed Optimizer excludes the address autocomplete scripts from JavaScript minification and combination."
sidebar_label: "SiteGround Speed Optimizer"
slug: /plugins/siteground-speed-optimizer
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with SiteGround Speed Optimizer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout PRO has compatibility code for SiteGround Speed Optimizer. It excludes the address autocomplete scripts from JavaScript minification, combination and async loading. It also excludes the Google Maps script from JavaScript combination. Lite has no SiteGround Speed Optimizer compatibility code."
      }
    },
    {
      "@type": "Question",
      "name": "Is automatic SiteGround Speed Optimizer compatibility included in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout PRO. Lite has no SiteGround Speed Optimizer compatibility code. Address autocomplete is a PRO feature."
      }
    },
    {
      "@type": "Question",
      "name": "Which scripts does PRO exclude from SiteGround Speed Optimizer JavaScript optimization?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO excludes: The Google address autocomplete script The Brasil API address autocomplete script The Google Maps script, from JavaScript combination No other Fluid Checkout scripts are excluded."
      }
    },
    {
      "@type": "Question",
      "name": "Does SiteGround Speed Optimizer cache the cart and checkout pages?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "SiteGround Speed Optimizer skips caching on the cart, checkout and account pages. The PRO compatibility code does not change caching."
      }
    },
    {
      "@type": "Question",
      "name": "Are there any Fluid Checkout settings for SiteGround Speed Optimizer?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There are no Fluid Checkout settings specific to SiteGround Speed Optimizer. PRO adds its exclusions automatically when SiteGround Speed Optimizer is active."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with SiteGround Speed Optimizer for WooCommerce

Fluid Checkout PRO has compatibility code for SiteGround Speed Optimizer. It excludes the address autocomplete scripts from JavaScript minification, combination and async loading. It also excludes the Google Maps script from JavaScript combination. Lite has no SiteGround Speed Optimizer compatibility code.

We recommend that you check the checkout with SiteGround Speed Optimizer active on a staging site before going live.

## Compatibility with SiteGround Speed Optimizer

- Address autocomplete scripts: PRO excludes the Google address autocomplete script and the Brasil API address autocomplete script from these SiteGround Speed Optimizer options:
    - JavaScript minification
    - JavaScript combination
    - Inline content in JavaScript combination
    - Async loading of JavaScript
- Google Maps: PRO excludes the Google Maps script ( `maps.googleapis.com/maps/api/js` ) from JavaScript combination.
- Scope: no other Fluid Checkout scripts are excluded. The compatibility code does not change CSS combination or caching.
- Address autocomplete: address autocomplete is a PRO feature. For details, see  [Google Address Autocomplete](https://fluidcheckout.com/docs/feature-google-address-autocomplete/) .
- Loading: the compatibility code loads only when SiteGround Speed Optimizer is active.

SiteGround Speed Optimizer is listed under caching and performance, marked as Fluid Checkout PRO, on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Checkout with the checkout steps active.](./img/siteground-checkout-steps.webp)

## Caching on cart and checkout pages

SiteGround Speed Optimizer skips caching on the cart, checkout and account pages. The PRO compatibility code does not change caching.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Address autocomplete scripts excluded from JavaScript minification, combination and async loading | None | Yes |
| Google Maps script excluded from JavaScript combination | None | Yes |
| CSS combination or caching changes | None | None |

## Recommended settings

There are no Fluid Checkout settings specific to SiteGround Speed Optimizer. PRO adds its exclusions automatically when SiteGround Speed Optimizer is active.

![SiteGround Speed Optimizer Frontend JavaScript settings.](./img/siteground-frontend-javascript-settings.webp)

## Known issues

- With Lite, check the checkout on a staging site before going live.
- Check the checkout with your SiteGround Speed Optimizer settings on a staging site before going live.
- If scripts do not work as expected: see  [Fix jQuery or JavaScript events not working](https://fluidcheckout.com/docs/troubleshoot-js-events/) .

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with SiteGround Speed Optimizer?

Fluid Checkout PRO has compatibility code for SiteGround Speed Optimizer. It excludes the address autocomplete scripts from JavaScript minification, combination and async loading. It also excludes the Google Maps script from JavaScript combination. Lite has no SiteGround Speed Optimizer compatibility code.

### Is automatic SiteGround Speed Optimizer compatibility included in Lite or PRO?

It is included in Fluid Checkout PRO. Lite has no SiteGround Speed Optimizer compatibility code. Address autocomplete is a PRO feature.

### Which scripts does PRO exclude from SiteGround Speed Optimizer JavaScript optimization?

PRO excludes:

- The Google address autocomplete script
- The Brasil API address autocomplete script
- The Google Maps script, from JavaScript combination

No other Fluid Checkout scripts are excluded.

### Does SiteGround Speed Optimizer cache the cart and checkout pages?

SiteGround Speed Optimizer skips caching on the cart, checkout and account pages. The PRO compatibility code does not change caching.

### Are there any Fluid Checkout settings for SiteGround Speed Optimizer?

No. There are no Fluid Checkout settings specific to SiteGround Speed Optimizer. PRO adds its exclusions automatically when SiteGround Speed Optimizer is active.
