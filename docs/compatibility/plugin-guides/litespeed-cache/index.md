---
title: "LiteSpeed Cache Compatibility with Fluid Checkout"
description: "Fluid Checkout PRO has compatibility code for LiteSpeed Cache that keeps Google Maps and address autocomplete scripts out of LiteSpeed JS optimization."
sidebar_label: "LiteSpeed Cache"
slug: /plugins/litespeed-cache
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with LiteSpeed Cache?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout PRO has compatibility code for LiteSpeed Cache. It keeps Google Maps and the PRO address autocomplete scripts out of LiteSpeed JS optimization. Lite has no LiteSpeed compatibility code."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout exclude checkout pages from the LiteSpeed page cache?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Fluid Checkout has no code for LiteSpeed page cache excludes, and it does not set DONOTCACHEPAGE. Check the cart and checkout on a staging site to see whether pages are served from the cache."
      }
    },
    {
      "@type": "Question",
      "name": "Which scripts does PRO exclude from LiteSpeed JS optimization?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO excludes: Google Maps The PRO Google address autocomplete script The PRO legacy Google address autocomplete script The PRO Brasil API address autocomplete script"
      }
    },
    {
      "@type": "Question",
      "name": "Is the LiteSpeed compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in PRO. Lite has no LiteSpeed compatibility code. Lite turns off LiteSpeed optimization only for signed admin preview requests, not for customer pages."
      }
    },
    {
      "@type": "Question",
      "name": "What should I check if the checkout does not work as expected with LiteSpeed Cache?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Check the checkout on a staging site with your LiteSpeed Cache settings as they are on your live site. For general checks, see Troubleshoot JS events, or contact support."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with LiteSpeed Cache

Fluid Checkout PRO has compatibility code for LiteSpeed Cache. It keeps Google Maps and the PRO address autocomplete scripts out of LiteSpeed JS optimization. Lite has no LiteSpeed compatibility code.

We recommend that you check the checkout and cart with LiteSpeed Cache active on a staging site before going live.

## Compatibility with LiteSpeed Cache

- JS optimization excludes: PRO adds these entries to the LiteSpeed list of scripts excluded from JS optimization:
- Google Maps ( `maps.googleapis.com/maps/api/js` )
- The PRO Google address autocomplete script
- The PRO legacy Google address autocomplete script
- The PRO Brasil API address autocomplete script
- Other LiteSpeed features: Fluid Checkout has no code for page cache excludes, CSS or UCSS excludes, defer or delay.
- Page caching: Fluid Checkout does not set DONOTCACHEPAGE.
- Admin preview: Lite turns off LiteSpeed optimization only for signed admin preview requests, not for customer pages.

The compatibility code loads only when LiteSpeed Cache is active.

For Google address autocomplete, see [Google Address Autocomplete](https://fluidcheckout.com/docs/feature-google-address-autocomplete/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| LiteSpeed JS optimization excludes | None | Google Maps and the PRO address autocomplete scripts |
| Page cache, CSS, defer or delay code | None | None |
| LiteSpeed optimization in the admin preview | Off for signed admin preview requests only | Same |

## Recommended settings

There are no Fluid Checkout settings for LiteSpeed Cache. PRO adds its JS excludes automatically.

## Known issues

- LiteSpeed JS and CSS optimization options: their effect on the checkout is not confirmed.

## Frequently asked questions

### Is Fluid Checkout compatible with LiteSpeed Cache?

Fluid Checkout PRO has compatibility code for LiteSpeed Cache. It keeps Google Maps and the PRO address autocomplete scripts out of LiteSpeed JS optimization. Lite has no LiteSpeed compatibility code.

### Does Fluid Checkout exclude checkout pages from the LiteSpeed page cache?

No. Fluid Checkout has no code for LiteSpeed page cache excludes, and it does not set DONOTCACHEPAGE. Check the cart and checkout on a staging site to see whether pages are served from the cache.

### Which scripts does PRO exclude from LiteSpeed JS optimization?

PRO excludes:

- Google Maps
- The PRO Google address autocomplete script
- The PRO legacy Google address autocomplete script
- The PRO Brasil API address autocomplete script

### Is the LiteSpeed compatibility code in Lite or PRO?

It is in PRO. Lite has no LiteSpeed compatibility code. Lite turns off LiteSpeed optimization only for signed admin preview requests, not for customer pages.

### What should I check if the checkout does not work as expected with LiteSpeed Cache?

Check the checkout on a staging site with your LiteSpeed Cache settings as they are on your live site. For general checks, see [Troubleshoot JS events](https://fluidcheckout.com/docs/troubleshoot-js-events/), or contact support.
