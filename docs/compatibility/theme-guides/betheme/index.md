---
title: "BeTheme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for BeTheme. See how Lite and PRO adjust checkout fields and the cart. The PRO side cart is off by default."
sidebar_label: "BeTheme"
slug: /themes/betheme
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the BeTheme theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for BeTheme since Lite 3.1.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BeTheme since PRO 2.1.4."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The optional \"Checkout progress\" setting does not turn the rest of the compatibility code on or off."
      }
    },
    {
      "@type": "Question",
      "name": "How do I show the theme's checkout progress section?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Integrations\", and turn on \"Checkout progress\" under \"Theme Betheme\". It is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO update the theme's free delivery message?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. When the theme's free delivery feature and threshold are set, PRO replaces the message on the cart page and updates it when the cart changes. This does not change shipping rates."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's header cart open the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the side cart on, the theme's header, top bar and sticky mobile menu cart controls open the side cart. The side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "What happens to the theme's checkout progress section on the thank you page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO removes the theme's checkout progress section from the thank you page when the \"Checkout progress\" setting is disabled. The setting is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with BeTheme for WooCommerce

Fluid Checkout has compatibility code for the BeTheme theme, available since Lite 3.1.5. Lite takes checkout field colors and borders from BeTheme and removes duplicate theme elements. Fluid Checkout PRO keeps BeTheme's free delivery progress message up to date on the cart page. You can optionally show BeTheme's checkout progress section on the checkout, cart and order received pages.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite): with the theme's header and footer, Lite adds the theme's container class and wraps the checkout in the theme's content wrappers.

Fields, buttons and styles (Lite):

- Lite takes form field colors, borders, corner radius and focus colors from the theme options.
- Lite sets the checkout field height, left padding and font size for this theme.
- Lite adds the theme's button class to the next step, save, coupon and login buttons.
- Lite hides an extra payment check element of the theme, and adjusts mobile padding, the order summary and dropdowns.

Checkout scripts and extra elements (Lite):

- Lite unloads a theme script on the checkout, except on the thank you and order pay pages.
- Lite removes the theme's return to cart link after the order submit button.
- Lite refreshes the header cart when the checkout updates.

Sticky elements (Lite): with the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's sticky top bar when a sticky header applies.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, fields, buttons and scripts | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Uses the same container with the theme's header and footer, unloads the same theme script, and adds the theme's button class to cart buttons |
| Free delivery message | No dedicated changes | Updates the theme's free delivery message on the cart page |
| Account and order pages | No dedicated order styles | Adds styles for edit address, order details, order pay and the thank you page |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. When on, PRO makes the theme's cart controls open the side cart, and hides the theme's own side cart panel |
| Theme checkout progress section | Optional, off by default | Optional on the cart page. On the thank you page, removes the section when the setting is off |

## Cart page and free delivery message in PRO

When the cart page uses the theme's header and footer, PRO uses the same container as the checkout. On the cart page, PRO unloads the same theme script and removes the theme's continue shopping link and cart totals heading. PRO adds the theme's button class to product loop add to cart and shipping calculator buttons.

When the theme's free delivery feature and threshold are set, PRO replaces the theme's free delivery message on the cart page and updates it when the cart changes. The message shows how much is left for free delivery, or that the order qualifies for free shipping, or the theme's custom translations. This changes only the displayed message. It does not change shipping rates.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

## Side cart in PRO

The side cart is a PRO feature and is off by default. With the side cart on, PRO makes the theme's header, top bar and sticky mobile menu cart controls open the side cart. PRO hides the theme's own side cart panel while the side cart is active, and adds the theme's button styling to side cart cross sells.

For more about this feature, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/). The PRO side cart is off by default.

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
| "Integrations" > "Theme Betheme" | "Checkout progress" | Off |

When "Checkout progress" is on, the theme's checkout progress section is added at the start of the checkout content. PRO adds the same section to the cart page. This setting does not turn the rest of the compatibility code on or off.

Find it in WP Admin > Fluid Checkout > Settings > Integrations.

These settings in WP Admin > Fluid Checkout > Settings control the PRO optimizations for these pages:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Thank you" | "Enable thank you page and order details optimizations" | On |
| "Cart" > "Side cart" | "Enable the side cart drawer" | Off |

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the BeTheme theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for BeTheme since Lite 3.1.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BeTheme since PRO 2.1.4.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The optional "Checkout progress" setting does not turn the rest of the compatibility code on or off.

### How do I show the theme's checkout progress section?

Go to WP Admin > Fluid Checkout > Settings, open "Integrations", and turn on "Checkout progress" under "Theme Betheme". It is off by default.

### Does PRO update the theme's free delivery message?

Yes. When the theme's free delivery feature and threshold are set, PRO replaces the message on the cart page and updates it when the cart changes. This does not change shipping rates.

### Does the theme's header cart open the side cart?

With PRO and the side cart on, the theme's header, top bar and sticky mobile menu cart controls open the side cart. The side cart is off by default.

### What happens to the theme's checkout progress section on the thank you page?

PRO removes the theme's checkout progress section from the thank you page when the "Checkout progress" setting is disabled. The setting is off by default.
