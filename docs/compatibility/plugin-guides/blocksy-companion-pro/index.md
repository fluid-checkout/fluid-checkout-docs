---
title: "Blocksy Companion (Premium) Compatibility: Fluid Checkout"
description: "Fluid Checkout has compatibility code for Blocksy Companion (Premium) by CreativeThemes. See how checkout and the PRO cart follow Blocksy light and dark modes."
sidebar_label: "Blocksy Companion Pro"
slug: /plugins/blocksy-companion-pro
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
        "name": "Is Blocksy Companion (Premium) compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the compatibility code since 3.1.9. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.8."
        }
      },
      {
        "@type": "Question",
        "name": "How is the checkout color mode chosen?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite uses the default of the Blocksy header color mode switcher, which can be light, dark or system. If the customer has switched to light or dark mode, that choice is used instead."
        }
      },
      {
        "@type": "Question",
        "name": "What happens if the header has no color mode switcher?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The color mode stays light unless the customer has saved a light or dark choice."
        }
      },
      {
        "@type": "Question",
        "name": "Does the cart page follow the Blocksy color mode?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, with PRO. PRO applies the same color mode to its cart page."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code load for the free Blocksy Companion?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads only for Blocksy Companion (Premium) in the folder `blocksy-companion-pro`."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Blocksy Companion (Premium) compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Blocksy Companion (Premium) is active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Blocksy Companion (Premium)

Fluid Checkout has compatibility code for Blocksy Companion (Premium) by CreativeThemes, available since Lite 3.1.9. Fluid Checkout follows the Blocksy light and dark color modes at checkout when Blocksy Companion (Premium) is active. Fluid Checkout PRO applies the same color mode on its cart page.

We recommend that you check the checkout in light and dark mode on a staging site before going live. With PRO, check the cart page as well.

## Compatibility with Blocksy Companion (Premium)

The compatibility code loads automatically when Blocksy Companion (Premium) is active. The plugin folder must keep its original name, `blocksy-companion-pro`.

- Checkout color mode: when the Blocksy header builder is available, Lite sets the checkout color mode to the default of the Blocksy header color mode switcher: light, dark or system.
- Customer's choice: if the customer has switched to light or dark mode with Blocksy, that choice overrides the default.
- No color mode switcher: the color mode switcher is a premium header item. If it is not in the header, the color mode stays light unless the customer has saved a light or dark choice.
- Dark mode styles: Lite adds its dark mode styles for the dark color mode.
- PRO cart page: PRO applies the same color mode to the cart page.
- Free Blocksy Companion: this compatibility code does not load for the free Blocksy Companion plugin, whose folder is `blocksy-companion`.

The Blocksy theme is a separate product with its own guide: [Blocksy compatibility](https://docs.fluidcheckout.com/compatibility/themes/blocksy/). That guide also describes this companion plugin.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout in Blocksy dark mode with Blocksy Companion (Premium).](./img/blocksy-companion-pro-checkout-dark.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Blocksy Companion (Premium) | Yes, since 3.1.9 | Included from Lite; additional PRO code since 2.1.8 |
| Checkout color mode | Yes | Included from Lite |
| Dark mode styles | Yes | Included from Lite |
| Cart page color mode | No change | Applies the same color mode on the cart page |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Blocksy Companion (Premium) is active.

The default color mode comes from the Blocksy header color mode switcher. If that switcher is not in the header, the color mode stays light unless the customer has saved a light or dark choice.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Blocksy Companion (Premium) compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the compatibility code since 3.1.9. Fluid Checkout PRO includes the Lite compatibility code and adds its own since PRO 2.1.8.

### How is the checkout color mode chosen?

Lite uses the default of the Blocksy header color mode switcher, which can be light, dark or system. If the customer has switched to light or dark mode, that choice is used instead.

### What happens if the header has no color mode switcher?

The color mode stays light unless the customer has saved a light or dark choice.

### Does the cart page follow the Blocksy color mode?

Yes, with PRO. PRO applies the same color mode to its cart page.

### Does this compatibility code load for the free Blocksy Companion?

No. It loads only for Blocksy Companion (Premium) in the folder `blocksy-companion-pro`.

### Do I need to turn on the Blocksy Companion (Premium) compatibility code?

No. It loads automatically when Blocksy Companion (Premium) is active.
