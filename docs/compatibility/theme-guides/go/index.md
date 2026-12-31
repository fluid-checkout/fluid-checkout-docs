---
title: "Go Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Go. See how Lite uses the theme's colors and My account layout, and what PRO adds for the cart and thank you page."
sidebar_label: "Go"
slug: /themes/go
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Go theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Go since Lite 1.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Go since PRO 2.1.8."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The \"My account layout\" setting controls only the wide layout on the My account page."
      }
    },
    {
      "@type": "Question",
      "name": "How do I turn off the wide layout on the My account page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Integrations\", and turn off \"My account layout\" under \"Theme Go\". It is on by default."
      }
    },
    {
      "@type": "Question",
      "name": "Which layout does PRO use on the thank you page with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO uses the wide layout for order details. In version 5.1.1, it uses this layout even when \"Use wide layout on thank you page\" is off. Check the thank you page on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the theme's header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Checkout\", and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "Does the wide My account layout place the account navigation beside the content on mobile?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The wide layout widens the WooCommerce content. It places the account navigation and content side by side on screens wider than 768px. The \"My account layout\" setting is on by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Go Theme for WooCommerce

Fluid Checkout has compatibility code for the Go theme by GoDaddy, available since Lite 1.5.0. Fluid Checkout uses Go's colors and layout at checkout and can show a wide layout on the My account page. Fluid Checkout PRO adds matching changes for the cart page and uses the wide layout for order details. This page describes the released behaviour of version 5.1.1.

We recommend that you check the checkout, cart and thank you page on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- Lite stops adding its own container class.
- When the checkout uses the theme's header and footer, Lite adds the theme's wide content wrapper classes.

Sticky elements (Lite): when the checkout uses the theme's header and footer and the theme's sticky header is enabled, Lite positions the sticky progress bar and sidebar relative to the theme's header.

Fields and buttons (Lite):

- Lite sets the checkout field height and left padding, and adjusts field borders.
- Lite uses the theme's secondary color as the field accent.
- Lite uses the theme's button colors, including hover colors, for primary and secondary buttons.

Checkout styles (Lite): the styles add mobile side padding, adjust coupon button padding and Select2 dropdowns, and style the selected payment and shipping method radio buttons.

My account (Lite): when the "My account layout" setting is on, Lite loads a wide layout for the My account page. It widens the WooCommerce content and, on screens wider than 768px, places the account navigation and content side by side.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). This theme is different from Goya, which has its own guide: [Goya](https://docs.fluidcheckout.com/compatibility/themes/goya/).

![Checkout with the theme active and the theme's header and footer.](./img/go-checkout-theme-header.webp)

![My account page with the theme active and the wide layout.](./img/go-my-account-wide-layout.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky elements, fields, buttons and styles | Yes | Same, PRO includes all Lite features |
| My account | Wide layout, when "My account layout" is on | Same, from Lite. Adds spacing for the EU VAT number field on the edit account page |
| Cart page | No dedicated cart changes | Uses the same wide content wrapper classes when the cart uses the theme's header and footer, and reuses the Lite content, coupon and shipping styles. Adjusts cart table borders and cross sell add to cart buttons |
| Thank you page | No dedicated changes | Uses the wide layout for order details |
| Address Book | No dedicated changes | Styles the selected Address Book entry at checkout |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. No dedicated side cart compatibility |

## Cart page, thank you page and Address Book in PRO

When the cart uses the theme's header and footer, PRO adds the same wide content wrapper classes as the checkout. PRO reuses the Lite content, coupon and shipping styles on the cart page, and adjusts cart table borders and cross sell add to cart buttons.

PRO uses the wide layout for order details on the thank you page with this theme. The wide layout is still skipped if order received sidebar sections are registered.

The setting "Use wide layout on thank you page" is in WP Admin > Fluid Checkout > Settings > "Thank you" > "Order details layout". It is off by default. With this theme, PRO uses the wide layout even when this setting is off.

PRO styles the selected Address Book entry at checkout, and adds spacing for the EU VAT number field on the edit account page.

For more about these pages, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/), [Thank you page](https://fluidcheckout.com/docs/feature-thank-you-page/) and [Address Book](https://fluidcheckout.com/docs/feature-address-book/).

![Optimized cart page with the theme active, with PRO.](./img/go-pro-cart-page.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

To keep the theme's header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Open "Checkout".
3. Set "Checkout template" to "Theme's header and footer".
4. Save the changes.

Check how the theme's header and footer look on the checkout page on a staging site before going live.

## Recommended settings

The compatibility code loads automatically. One optional setting is specific to this theme:

| Settings section | Setting | Default |
|---|---|---|
| "Integrations" > "Theme Go" | "My account layout" | On |

Find it in WP Admin > Fluid Checkout > Settings > Integrations. The checkbox is labelled: Enable wide layout on "My account" page.

The PRO cart page uses the setting "Enable cart page optimizations" in WP Admin > Fluid Checkout > Settings > "Cart". It is on by default.

The theme container and sticky header changes apply only when the checkout or cart uses the theme's header and footer. The sticky positioning also requires the theme's sticky header. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

## Known issues

- Thank you page: in version 5.1.1, with PRO, the thank you page with this theme can show the theme's page title or progress bar, or be squeezed into a narrow column. Check the thank you page on a staging site before going live.
- Thank you page wide layout: in version 5.1.1, with PRO, this theme uses the wide layout on the thank you page, even when "Use wide layout on thank you page" is off. Check the thank you page on a staging site before going live.
- Side cart: the PRO side cart is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Go theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Go since Lite 1.5.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Go since PRO 2.1.8.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The "My account layout" setting controls only the wide layout on the My account page.

### How do I turn off the wide layout on the My account page?

Go to WP Admin > Fluid Checkout > Settings, open "Integrations", and turn off "My account layout" under "Theme Go". It is on by default.

### Which layout does PRO use on the thank you page with this theme?

PRO uses the wide layout for order details. In version 5.1.1, it uses this layout even when "Use wide layout on thank you page" is off. Check the thank you page on a staging site before going live.

### How do I keep the theme's header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Does the wide My account layout place the account navigation beside the content on mobile?

The wide layout widens the WooCommerce content. It places the account navigation and content side by side on screens wider than 768px. The "My account layout" setting is on by default.
