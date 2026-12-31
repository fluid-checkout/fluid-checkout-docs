---
title: "WooCommerce Authorize.Net Gateway Compatibility"
description: "Fluid Checkout has compatibility styles for WooCommerce Authorize.Net Gateway. See how the card icon, validation check mark and PRO express buttons are styled."
sidebar_label: "Authorize.Net"
slug: /plugins/woocommerce-gateway-authorize-net-cim
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for WooCommerce Authorize.Net Gateway?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite adjusts the position of the card icon and the validation check mark on the Authorize.Net card number field. PRO adjusts the width of the gateway's express payment buttons."
      }
    },
    {
      "@type": "Question",
      "name": "Is WooCommerce Authorize.Net Gateway compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The card number field styles are included in Fluid Checkout Lite since 1.4.2. Fluid Checkout PRO includes those styles and adds the express payment button width adjustment since PRO 4.0.1."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO move the Authorize.Net express buttons into the express checkout section?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. PRO adjusts the width of the gateway's express payment buttons, but does not move them into the express checkout section."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code change how payments are processed?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code consists of styles only."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the WooCommerce Authorize.Net Gateway compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when WooCommerce Authorize.Net Gateway is active."
      }
    },
    {
      "@type": "Question",
      "name": "Is there a right-to-left version of the card icon styles for the Authorize.Net gateway?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. The Lite style that places the card brand icon inside the card number field, toward the end of the field, has a right-to-left build. PRO includes those styles."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WooCommerce Authorize.Net Gateway

Fluid Checkout has compatibility styles for WooCommerce Authorize.Net Gateway by SkyVerge, available since Lite 1.4.2. Fluid Checkout adjusts the position of the card icon and the validation check mark on the Authorize.Net card number field. Fluid Checkout PRO includes those styles and adjusts the width of the gateway's express payment buttons.

We recommend that you check the card number field and the express payment buttons on a staging site before going live.

## Compatibility with WooCommerce Authorize.Net Gateway

The compatibility styles load automatically when WooCommerce Authorize.Net Gateway is active.

Lite adjusts the card number field:

- Card icon: Lite places the card brand icon inside the card number field, toward the end of the field.
- Validation check mark: Lite moves the check mark that shows a valid card number further inward, so it does not overlap the card icon.

PRO adjusts the express payment buttons:

- Express payment buttons: PRO limits the width of the gateway's external checkout buttons shown in the checkout notices area to the available width.

The compatibility code consists of styles only. PRO does not move this gateway's express buttons into the express checkout section.

For other compatible plugins, see the [plugin compatibility list](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Card icon position in the card number field | Yes, since 1.4.2 | Included from Lite |
| Validation check mark position in the card number field | Yes | Included from Lite |
| Width of the gateway's express payment buttons | No dedicated style | Yes, since 4.0.1 |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Authorize.Net Gateway is active.

## Known issues

- Express checkout section: PRO does not move this gateway's express buttons into the express checkout section.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `woocommerce-gateway-authorize-net-cim` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Authorize.Net Gateway?

Lite adjusts the position of the card icon and the validation check mark on the Authorize.Net card number field. PRO adjusts the width of the gateway's express payment buttons.

### Is WooCommerce Authorize.Net Gateway compatibility included in Fluid Checkout Lite or PRO?

The card number field styles are included in Fluid Checkout Lite since 1.4.2. Fluid Checkout PRO includes those styles and adds the express payment button width adjustment since PRO 4.0.1.

### Does PRO move the Authorize.Net express buttons into the express checkout section?

No. PRO adjusts the width of the gateway's express payment buttons, but does not move them into the express checkout section.

### Does the compatibility code change how payments are processed?

No. The compatibility code consists of styles only.

### Do I need to turn on the WooCommerce Authorize.Net Gateway compatibility code?

No. It loads automatically when WooCommerce Authorize.Net Gateway is active.

### Is there a right-to-left version of the card icon styles for the Authorize.Net gateway?

Yes. The Lite style that places the card brand icon inside the card number field, toward the end of the field, has a right-to-left build. PRO includes those styles.
