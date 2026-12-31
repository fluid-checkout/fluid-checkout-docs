---
title: "Oxygen Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Oxygen. See how the checkout template, fields and layout adapt to Oxygen, including Oxygen 6."
sidebar_label: "Oxygen"
slug: /plugins/oxygen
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
        "name": "What does the compatibility code do for Oxygen?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It adapts the checkout template, fields and layout for Oxygen. PRO also adapts the cart and order pages."
        }
      },
      {
        "@type": "Question",
        "name": "Is Oxygen compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite includes the Oxygen compatibility code since 2.0.2. Fluid Checkout PRO adds its own Oxygen compatibility code since PRO 1.3.3. Both Lite and PRO can use the Breakdance compatibility code with Oxygen 6 since 5.0.1, when Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code support Oxygen 6?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes, since Lite 5.0.1 and PRO 5.0.1. When Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin, Lite and PRO load the Breakdance compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "Which checkout template does Oxygen use?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "In the Oxygen or Breakdance builder, or when the checkout uses the theme's header and footer, the compatibility code turns off the dedicated checkout page template. In the default distraction-free checkout, it keeps that template. \"Checkout template\" is set to \"Distraction free header and footer\" by default."
        }
      },
      {
        "@type": "Question",
        "name": "Why is the PRO order received page empty with Oxygen 6?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "In version 5.1.1, with Oxygen 6 or Breakdance, the PRO order received page is empty when \"Enable thank you page and order details optimizations\" is off. Check the order received page on a staging site before going live."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the Oxygen compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when Oxygen is active."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer force the Oxygen 6 layout for pages without a builder layout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. The developer filter fc_oxygen_six_should_use_themeless_fc_container_layout can force the Oxygen 6 layout without a builder layout on or off. Return true to force this layout on, or false to turn it off. The filter works only when Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin, and the standalone Breakdance plugin is not active."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Oxygen

Fluid Checkout has compatibility code for Oxygen by Soflyy, available since Lite 2.0.2. Fluid Checkout adapts the checkout template, fields and layout for Oxygen. Since Lite 5.0.1, Fluid Checkout can use the Breakdance compatibility code with Oxygen 6. Fluid Checkout PRO includes the same compatibility code and adds changes for the cart and order pages.

We recommend using a staging site to check the checkout on an Oxygen page before going live. Check the checkout in each layout the site uses, including Oxygen pages with and without a builder layout. With PRO, place a test order and check the cart and order received pages.

## Compatibility with Oxygen

The compatibility code loads automatically when Oxygen is active.

- Checkout page template: Lite turns off its own checkout page template when the request comes from the Oxygen or Breakdance builder, or when the checkout uses the theme's header and footer. In the default distraction-free checkout, Lite keeps its own template.
- Fields and place order button: Lite adjusts the height and corners of checkout fields, the padding of dropdown fields and the padding of the place order section inside Oxygen checkout. When Oxygen 6 uses the Breakdance compatibility code, the Breakdance design values are used instead.
- Oxygen 6: when Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin, Lite loads the Breakdance compatibility code. If the standalone Breakdance plugin is active, that plugin loads the same code. Lite then loads the Breakdance compatibility styles on the checkout, address and order pages. PRO adds Breakdance compatibility styles for the cart and order details. The [Breakdance compatibility guide](https://docs.fluidcheckout.com/compatibility/plugins/breakdance/) covers Breakdance itself. Oxygen 6 and Breakdance share an issue with the PRO order received page (see Known issues).
- Oxygen 6 pages without a builder layout: when an Oxygen 6 page does not use the distraction-free template and has no builder layout, Lite limits the width of the checkout and centers it. PRO does the same for the cart and adapts the layout of the order received, view order and order pay pages. PRO also turns off the wide layout for order details.
- PRO cart and order pay templates: PRO turns off its cart page template in the builder or when the cart uses the theme's header and footer. It turns off its order pay page template in the builder or when the checkout uses the theme's header and footer. PRO also adjusts the dropdown padding on the PRO cart.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout on an Oxygen page with the Oxygen-built site header and footer.](./img/oxygen-checkout.webp)

![PRO cart page with Oxygen.](./img/oxygen-pro-cart.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for Oxygen | Yes, since 2.0.2 | Included from Lite; additional PRO code since 1.3.3 |
| Oxygen 6 uses the Breakdance compatibility code | Yes, since 5.0.1 | Included from Lite; additional PRO code since 5.0.1 |
| PRO cart and order pay templates | Not applicable | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Oxygen is active.

In WP Admin > Fluid Checkout > Settings, under "Checkout", "Checkout template" is set to "Distraction free header and footer" by default. The other option is "Theme's header and footer".

## Known issues

- Order received page: in version 5.1.1, with Oxygen 6 or Breakdance, the PRO order received page is empty when "Enable thank you page and order details optimizations" is off. If you turn this setting off, place a test order and check the order received page on a staging site before going live.
- URLs with an action parameter: any frontend request whose URL contains an action parameter is treated as a builder request, which turns off the dedicated page templates for that request. If your checkout uses such URLs, check them on a staging site before going live.
- Dark mode: the dedicated Oxygen compatibility code has no separate dark mode rules.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `oxygen`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Oxygen?

It adapts the checkout template, fields and layout for Oxygen. PRO also adapts the cart and order pages.

### Is Oxygen compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite includes the Oxygen compatibility code since 2.0.2. Fluid Checkout PRO adds its own Oxygen compatibility code since PRO 1.3.3. Both Lite and PRO can use the Breakdance compatibility code with Oxygen 6 since 5.0.1, when Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin.

### Does the compatibility code support Oxygen 6?

Yes, since Lite 5.0.1 and PRO 5.0.1. When Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin, Lite and PRO load the Breakdance compatibility code.

### Which checkout template does Oxygen use?

In the Oxygen or Breakdance builder, or when the checkout uses the theme's header and footer, the compatibility code turns off the dedicated checkout page template. In the default distraction-free checkout, it keeps that template. "Checkout template" is set to "Distraction free header and footer" by default.

### Why is the PRO order received page empty with Oxygen 6?

In version 5.1.1, with Oxygen 6 or Breakdance, the PRO order received page is empty when "Enable thank you page and order details optimizations" is off. Check the order received page on a staging site before going live.

### Do I need to turn on the Oxygen compatibility code?

No. It loads automatically when Oxygen is active.

### Can a developer force the Oxygen 6 layout for pages without a builder layout?

Yes. The developer filter fc_oxygen_six_should_use_themeless_fc_container_layout can force the Oxygen 6 layout without a builder layout on or off. Return true to force this layout on, or false to turn it off. The filter works only when Oxygen 6 runs in Oxygen mode and includes the Breakdance WooCommerce subplugin, and the standalone Breakdance plugin is not active.
