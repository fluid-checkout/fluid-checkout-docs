---
title: "Debloat Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Debloat. See how the checkout fonts stylesheet and the PRO international phone number stylesheet are excluded."
sidebar_label: "Debloat"
slug: /plugins/debloat
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Debloat?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It excludes the fonts stylesheet of the checkout from Debloat's CSS optimization. PRO also excludes the international phone number stylesheet."
      }
    },
    {
      "@type": "Question",
      "name": "Is Debloat compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The fonts stylesheet exclusion is included in Fluid Checkout Lite since 4.0.1. Fluid Checkout PRO includes it and adds the exclusion of the international phone number stylesheet since PRO 3.0.1."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to add the fonts stylesheet and the international phone number stylesheet to Debloat's exclusion list?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The fonts stylesheet, and in PRO the international phone number stylesheet, are excluded from Debloat's CSS optimization automatically. The compatibility code does not exclude other Fluid Checkout stylesheets or scripts."
      }
    },
    {
      "@type": "Question",
      "name": "Can I use Debloat and Digits together?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When Debloat and Digits are both active, Fluid Checkout's compatibility code for the two plugins conflicts and causes a PHP fatal error, in Lite and PRO. This does not happen with either plugin alone. Avoid running Debloat and Digits together with Fluid Checkout."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Debloat compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Debloat is active."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Debloat

Fluid Checkout has compatibility code for Debloat by asadkn, available since Lite 4.0.1. Fluid Checkout excludes its fonts stylesheet from Debloat's CSS optimization. Fluid Checkout PRO also excludes the international phone number stylesheet.

We recommend that you check the checkout fonts on a staging site before going live.

## Compatibility with Debloat

The compatibility code loads automatically when Debloat is active.

- Custom fonts: Lite excludes the fonts stylesheet of the checkout from Debloat's CSS optimization.
- International phone number: PRO also excludes the stylesheet of the PRO international phone number field.
- Automatic exclusion: the exclusion applies automatically. You do not need to add these stylesheets to Debloat's exclusion list.

The exclusion covers only these stylesheets. The compatibility code does not change Debloat's JavaScript optimization or other performance settings.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Perfmatters](https://docs.fluidcheckout.com/compatibility/plugins/perfmatters/) and [Digits](https://docs.fluidcheckout.com/compatibility/plugins/digits/) (see Known issues).

![Checkout with the checkout fonts while Debloat CSS optimization is active.](./img/debloat-checkout-fonts.webp)

![PRO checkout with the international phone number field while Debloat is active.](./img/debloat-pro-phone-field.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Fonts stylesheet excluded from Debloat's CSS optimization | Yes, since 4.0.1 | Included from Lite |
| International phone number stylesheet excluded | No | Yes, since 3.0.1 |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Debloat is active.

Debloat has its own settings "Optimize CSS" and "Optimize CSS: Remove Unused".

## Known issues

- Debloat and Digits: When Debloat and Digits are both active, Fluid Checkout's compatibility code for the two plugins conflicts and causes a PHP fatal error, in Lite and PRO. This does not happen with either plugin alone. Avoid running Debloat and Digits together with Fluid Checkout.
- Other stylesheets: the compatibility code excludes only the fonts stylesheet and, in PRO, the international phone number stylesheet.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `debloat`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Debloat?

It excludes the fonts stylesheet of the checkout from Debloat's CSS optimization. PRO also excludes the international phone number stylesheet.

### Is Debloat compatibility included in Fluid Checkout Lite or PRO?

The fonts stylesheet exclusion is included in Fluid Checkout Lite since 4.0.1. Fluid Checkout PRO includes it and adds the exclusion of the international phone number stylesheet since PRO 3.0.1.

### Do I need to add the fonts stylesheet and the international phone number stylesheet to Debloat's exclusion list?

No. The fonts stylesheet, and in PRO the international phone number stylesheet, are excluded from Debloat's CSS optimization automatically. The compatibility code does not exclude other Fluid Checkout stylesheets or scripts.

### Can I use Debloat and Digits together?

When Debloat and Digits are both active, Fluid Checkout's compatibility code for the two plugins conflicts and causes a PHP fatal error, in Lite and PRO. This does not happen with either plugin alone. Avoid running Debloat and Digits together with Fluid Checkout.

### Do I need to turn on the Debloat compatibility code?

No. It loads automatically when Debloat is active.
