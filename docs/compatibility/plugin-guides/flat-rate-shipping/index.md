---
title: "Flat Rate Shipping Method Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Flat Rate Shipping Method for WooCommerce. See how Lite shows shipping tooltips, subtitles and estimated delivery."
sidebar_label: "Flat Rate Shipping"
slug: /plugins/flat-rate-shipping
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
        "name": "Is compatibility with Flat Rate Shipping Method for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Flat Rate Shipping Method for WooCommerce since Lite 4.1.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Flat Rate Shipping Method for WooCommerce since PRO 3.1.2."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Where do the shipping method tooltips appear?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adds a tooltip icon to the shipping method label when the shipping method's display type is \"tooltip\". The tooltip appears on hover."
        }
      },
      {
        "@type": "Question",
        "name": "Where is the estimated delivery shown?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Lite adds the estimated delivery text saved for the shipping method to its description, on a new line if a description already exists."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite has a right-to-left stylesheet for this plugin, and PRO has a separate right-to-left stylesheet for its cart page."
        }
      },
      {
        "@type": "Question",
        "name": "Is there separate compatibility code for another Dotstore flat rate plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "This page covers Flat Rate Shipping Method for WooCommerce in the folder woo-extra-flat-rate. There is a separate compatibility file for Advanced Flat Rate Shipping For WooCommerce Premium by Dotstore, in the folder advanced-flat-rate-shipping-for-woocommerce-premium."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Flat Rate Shipping Method for WooCommerce

Fluid Checkout has compatibility code for Flat Rate Shipping Method for WooCommerce by Dotstore, available since Lite 4.1.2. It shows the shipping plugin's tooltips next to shipping method names and adds estimated delivery information to shipping method descriptions. Fluid Checkout PRO applies the same tooltip styles to its cart page. Advanced Flat Rate Shipping For WooCommerce Premium is a separate product with its own guide: [Advanced Flat Rate Shipping Premium compatibility](https://docs.fluidcheckout.com/compatibility/plugins/advanced-flat-rate-shipping-premium/).

We recommend that you check the cart and checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Shipping method tooltips (Lite): Lite removes the shipping plugin's tooltip and subtitle output from after the shipping rate. When the shipping method's display type is "tooltip", Lite adds a tooltip icon to the shipping method label.

Shipping method subtitles (Lite): for advanced flat rate shipping methods whose display type is "subtitle", Lite shows the shipping plugin's subtitle after the shipping rate.

Estimated delivery (Lite): Lite adds the estimated delivery text saved for the shipping method to its description, on a new line if a description already exists.

Shipping labels (Lite): Lite removes the change that the shipping plugin makes to the shipping method labels used on the cart and at checkout.

Checkout styles (Lite): Lite allows tooltips to extend outside the shipping method list and displays tooltips on hover.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout with a flat rate shipping method and its tooltip opened on hover.](./img/flat-rate-shipping-checkout-tooltip.webp)

![Checkout with a flat rate shipping method showing a subtitle and estimated delivery.](./img/flat-rate-shipping-checkout-subtitle-delivery.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Tooltips, subtitles, estimated delivery and checkout styles | Yes | Same, PRO includes all Lite features |
| PRO cart styles | No dedicated compatibility code | Applies the same shipping method and tooltip styles to the PRO cart page |

## Cart page in PRO

PRO applies the same shipping method and tooltip styles to the PRO cart page.

![PRO cart page with flat rate shipping methods.](./img/flat-rate-shipping-pro-cart-shipping-methods.webp)

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

This PRO setting is in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" > "Cart optimizations" | "Enable cart page optimizations" | On |

The shipping plugin saves a display type, "tooltip" or "subtitle", and the estimated delivery for each shipping method.

Before going live: on a staging site, check the shipping methods at checkout, including tooltips, subtitles and estimated delivery text. With PRO, check the same shipping methods on the cart page.

## Known issues

- Availability of the changes: the changes to tooltips, subtitles, estimated delivery and shipping labels apply only when the shipping plugin provides the component that this compatibility code uses. Check the shipping methods on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woo-extra-flat-rate`. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Flat Rate Shipping Method for WooCommerce included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Flat Rate Shipping Method for WooCommerce since Lite 4.1.2. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Flat Rate Shipping Method for WooCommerce since PRO 3.1.2.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### Where do the shipping method tooltips appear?

Lite adds a tooltip icon to the shipping method label when the shipping method's display type is "tooltip". The tooltip appears on hover.

### Where is the estimated delivery shown?

Lite adds the estimated delivery text saved for the shipping method to its description, on a new line if a description already exists.

### Are there right-to-left styles for this plugin?

Yes. Lite has a right-to-left stylesheet for this plugin, and PRO has a separate right-to-left stylesheet for its cart page.

### Is there separate compatibility code for another Dotstore flat rate plugin?

This page covers Flat Rate Shipping Method for WooCommerce in the folder woo-extra-flat-rate. There is a separate compatibility file for Advanced Flat Rate Shipping For WooCommerce Premium by Dotstore, in the folder advanced-flat-rate-shipping-for-woocommerce-premium.
