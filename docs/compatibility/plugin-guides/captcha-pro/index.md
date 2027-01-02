---
title: "Captcha Pro by BestWebSoft and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Captcha Pro by BestWebSoft. See how Lite and PRO move the captcha to the payment step and how to choose its position."
sidebar_label: "Captcha Pro"
slug: /plugins/captcha-pro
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
        "name": "Is compatibility with Captcha Pro by BestWebSoft included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Captcha Pro by BestWebSoft since Lite 1.4.2. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for Captcha Pro by BestWebSoft."
        }
      },
      {
        "@type": "Question",
        "name": "Where does the captcha appear by default?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "By default, the captcha appears at the end of the payment step, before the place order section."
        }
      },
      {
        "@type": "Question",
        "name": "How do I place the captcha before the place order button?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Go to WP Admin > Fluid Checkout > Settings > Integrations. Under \"Captcha Pro by BestWebSoft\", set \"Captcha position\" to \"Before place order button\". Some positions might not work depending on the captcha type chosen."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Captcha Pro by BestWebSoft

Fluid Checkout has compatibility code for Captcha Pro by BestWebSoft, available since Lite 1.4.2. It moves the captcha from the billing form to the position chosen in the checkout settings. Fluid Checkout PRO includes the same compatibility code.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

This page covers the plugin in the folder `captcha-pro`.

Captcha position (Lite): the captcha plugin adds its checkout captcha only when it is enabled for the WooCommerce checkout form. Lite removes the captcha from after the billing form and places it according to the "Captcha position" setting:

| Option | Position at checkout |
|---|---|
| "Before place order section" (default) | At the end of the payment step |
| "Before place order button" | Before the place order button |

![Payment step with the captcha before the place order section.](./img/captcha-pro-checkout-payment.webp)

Some positions might not work depending on the captcha type chosen.

This page does not cover the separate, free plugin named Captcha by BestWebSoft.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for this plugin | Yes, since 1.4.2 | Included from Lite; no dedicated code |
| Captcha position | Moves the captcha to the position chosen in the settings | Included from Lite; no dedicated code |

## Recommended settings

Enable the captcha for the WooCommerce checkout form in the captcha plugin.

In WP Admin > Fluid Checkout > Settings > Integrations, under "Captcha Pro by BestWebSoft":

| Setting | Default |
|---|---|
| "Captcha position" | "Before place order section" |

Before going live, check on a staging site that the captcha appears in the chosen position with the captcha type your site uses.

## Known issues

- Captcha order at the end of the payment step: in version 5.1.1, in Lite and PRO, the captcha still moves to the chosen position. With "Before place order section", the default, the order of the captcha relative to other content at the end of the payment step can change. Before going live, check the order of the captcha and the other content at the end of the payment step on a staging site.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Captcha Pro by BestWebSoft included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Captcha Pro by BestWebSoft since Lite 1.4.2. Fluid Checkout PRO includes all Lite features, including this compatibility code, and has no dedicated compatibility code for Captcha Pro by BestWebSoft.

### Where does the captcha appear by default?

By default, the captcha appears at the end of the payment step, before the place order section.

### How do I place the captcha before the place order button?

Go to WP Admin > Fluid Checkout > Settings > Integrations. Under "Captcha Pro by BestWebSoft", set "Captcha position" to "Before place order button". Some positions might not work depending on the captcha type chosen.
