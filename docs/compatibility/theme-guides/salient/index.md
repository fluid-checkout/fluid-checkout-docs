---
title: "Salient Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Salient. See how Lite and PRO use the theme's accent colors and adjust checkout fields, the cart and orders."
sidebar_label: "Salient"
slug: /themes/salient
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Salient theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Salient since Lite 3.1.8. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Salient since PRO 2.1.7."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off."
      }
    },
    {
      "@type": "Question",
      "name": "Does the checkout use the theme's colors?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite reads the theme's accent color and extra color for primary and secondary buttons and the field accent."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO change on the cart page with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the cart page uses the theme's header and footer, PRO uses the same container as the checkout. PRO reuses several Lite styles. It also adjusts cart product links, cross sell lists, item removal links, the proceed to checkout button and shipping calculator spacing."
      }
    },
    {
      "@type": "Question",
      "name": "When does the theme's header affect the sticky progress bar and sidebar?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's header. PRO does the same for the cart sidebar when the cart page uses the theme's header and footer."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Salient Theme for WooCommerce

Fluid Checkout has compatibility code for the Salient theme, available since Lite 3.1.8. Lite uses Salient's accent colors for checkout buttons and adjusts checkout fields and layout. Fluid Checkout PRO adds matching changes for the cart page and order details.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite): with the theme's header and footer, Lite adds the theme's container class to the checkout content.

Colors and fields (Lite):

- Lite reads the theme's accent color and extra color for primary and secondary buttons and the field accent.
- Lite sets the checkout field height, left padding, border radius and font size for this theme.

Sticky elements (Lite): with the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's header.

Checkout styles (Lite): the styles adjust mobile checkout side padding, make payment and shipping method labels inherit the text color, add a hover and focus effect to the next step button, and adjust Select2 dropdowns and form text.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, colors, fields and styles | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Uses the same container with the theme's header and footer, reuses several Lite styles, and adjusts cart links, buttons and spacing |
| Account details | No dedicated styles | Reuses the Lite form field styles |
| Order details | No dedicated order styles | Adjusts the order status bar, order details sections, order table and secondary thank you notice |
| Side cart | No dedicated side cart code | No dedicated side cart compatibility. The PRO side cart is off by default |

## Cart page and order details in PRO

When the cart page uses the theme's header and footer, PRO uses the same container as the checkout. On the cart page, PRO reuses several Lite styles. PRO also:

- Adjusts cart product links to the theme's accent color.
- Removes cross sell list bullets.
- Styles item removal links.
- Removes the hover effect from the proceed to checkout button.
- Adjusts shipping calculator spacing.

PRO reuses the Lite form field styles on account details.

On order details, PRO adjusts the order status bar, order details sections, order table and secondary thank you notice.

For more about these pages, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/) and [Thank you page](https://fluidcheckout.com/docs/feature-thank-you-page/).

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

No setting is specific to this theme. The compatibility code loads automatically.

The theme container and the sticky progress bar and sidebar changes apply only when the page uses the theme's header and footer. To use these, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above.

## Known issues

- Side cart: the side cart is a PRO feature and is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Salient theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Salient since Lite 3.1.8. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Salient since PRO 2.1.7.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout use the theme's colors?

Yes. Lite reads the theme's accent color and extra color for primary and secondary buttons and the field accent.

### What does PRO change on the cart page with this theme?

When the cart page uses the theme's header and footer, PRO uses the same container as the checkout. PRO reuses several Lite styles. It also adjusts cart product links, cross sell lists, item removal links, the proceed to checkout button and shipping calculator spacing.

### When does the theme's header affect the sticky progress bar and sidebar?

When the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's header. PRO does the same for the cart sidebar when the cart page uses the theme's header and footer.
