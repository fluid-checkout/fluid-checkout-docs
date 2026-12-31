---
title: "Polylang Compatibility for Multilingual WooCommerce Checkout"
description: "Fluid Checkout has compatibility code for Polylang. See how the checkout header logo links to the home page of the current language, plus Lite and PRO details."
sidebar_label: "Polylang"
slug: /plugins/polylang
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Polylang?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Polylang. With Polylang, the logo in the Fluid Checkout checkout header links to the home page of the current language. The compatibility code is part of Fluid Checkout Lite."
      }
    },
    {
      "@type": "Question",
      "name": "Does the checkout logo link to the home page of the current language?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, for the logo in the Fluid Checkout checkout header, which is used with the distraction free header and footer. The compatibility code sets that logo link to the Polylang home page of the current language. If you use the theme's header and footer, check the logo link on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How do I translate Fluid Checkout strings on a Polylang site?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has no Polylang specific string handling. Its strings use the standard WordPress translation functions. See How to translate Fluid Checkout plugins."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout support right to left languages with Polylang?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Right to left styles load when the site language is right to left. This is general support that depends on the language direction, not on Polylang."
      }
    },
    {
      "@type": "Question",
      "name": "Is the Polylang compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in Fluid Checkout Lite. Fluid Checkout PRO has no Polylang code of its own. The compatibility code is for Polylang itself. Fluid Checkout has no code that references Polylang for WooCommerce."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Polylang

Fluid Checkout has compatibility code for Polylang. With Polylang, the logo in the Fluid Checkout checkout header links to the home page of the current language. The compatibility code is part of Fluid Checkout Lite. It is for Polylang itself, and Fluid Checkout has no code that references the separate Polylang for WooCommerce add-on.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with Polylang

- Checkout header logo link: the compatibility code sets the link of the logo in the Fluid Checkout checkout header to the Polylang home page of the current language.
- Where it applies: the Fluid Checkout checkout header is used with the distraction free header and footer, the default "Checkout template" option.
- Loading: the compatibility code loads only when Polylang is active.
- Scope: the code is for Polylang itself. Nothing in it depends on Polylang for WooCommerce.

Polylang is listed under other plugins on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Checkout on a Polylang site in a second language, with the distraction free header.](./img/polylang-checkout-second-language.webp)

## Checkout header logo link and the current language home page

The logo in the Fluid Checkout checkout header links to the home page. On a Polylang site, the compatibility code points that link to the home page of the current language, both when the header shows a logo image and when it shows the site name.

With the theme's header and footer, the header comes from the theme. If you use the theme's header and footer, check the logo link on a staging site before going live.

![Checkout header logo on the German checkout of a Polylang site.](./img/polylang-checkout-header-logo.webp)

## Translating Fluid Checkout strings on a Polylang site

Fluid Checkout has no Polylang specific string handling. Its strings use the standard WordPress translation functions.

For how to translate the plugins, see [How to translate Fluid Checkout plugins](https://fluidcheckout.com/docs/how-to-translate-fluid-checkout-plugins/).

## Right to left languages on the checkout

Right to left styles load when the site language is right to left. This depends on the language direction, not on Polylang specifically.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout header logo link to the current language home page | Yes | Same, from Lite code |
| Polylang compatibility file in PRO | Not applicable | None |
| Polylang specific string handling | None | None |
| Right to left styles | Yes, general support | Yes, general support |

## Recommended settings

There are no Fluid Checkout settings specific to Polylang. The logo link applies to the Fluid Checkout checkout header, which is used with the default "Checkout template" option, "Distraction free header and footer", in WP Admin > Fluid Checkout > Settings.

## Known issues

- Polylang for WooCommerce: Fluid Checkout has no code that references this add-on. If you use Polylang for WooCommerce, check it on a staging site before going live.
- PRO cart, side cart and order received pages: there is no Polylang code for these pages.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Polylang?

Fluid Checkout has compatibility code for Polylang. With Polylang, the logo in the Fluid Checkout checkout header links to the home page of the current language. The compatibility code is part of Fluid Checkout Lite.

### Does the checkout logo link to the home page of the current language?

Yes, for the logo in the Fluid Checkout checkout header, which is used with the distraction free header and footer. The compatibility code sets that logo link to the Polylang home page of the current language. If you use the theme's header and footer, check the logo link on a staging site before going live.

### How do I translate Fluid Checkout strings on a Polylang site?

Fluid Checkout has no Polylang specific string handling. Its strings use the standard WordPress translation functions. See [How to translate Fluid Checkout plugins](https://fluidcheckout.com/docs/how-to-translate-fluid-checkout-plugins/).

### Does Fluid Checkout support right to left languages with Polylang?

Yes. Right to left styles load when the site language is right to left. This is general support that depends on the language direction, not on Polylang.

### Is the Polylang compatibility code in Lite or PRO?

It is in Fluid Checkout Lite. Fluid Checkout PRO has no Polylang code of its own. The compatibility code is for Polylang itself. Fluid Checkout has no code that references Polylang for WooCommerce.
