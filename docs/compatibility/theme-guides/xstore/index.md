---
title: "XStore Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for XStore. See its checkout colors, dark mode and wide thank you page. The PRO side cart is off by default."
sidebar_label: "XStore"
slug: /themes/xstore
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the XStore theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for XStore since Lite 3.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for XStore since PRO 2.0.3."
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
      "name": "Does the checkout follow the theme's dark mode?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite reads the theme's dark styles option and applies the plugin's dark mode styles."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's header cart open the side cart?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, the side cart on, and XStore Core active, the theme's header cart opens the side cart. The side cart is off by default."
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
      "name": "Is there a right-to-left build of the styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite has no separate right-to-left source build of its main stylesheet for this theme. PRO has right-to-left builds for the cart and side cart styles. The PRO side cart is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with XStore Theme for WooCommerce

Fluid Checkout has compatibility code for the XStore theme by 8theme, available since Lite 3.0.3. Lite uses XStore's colors for checkout fields and buttons and follows XStore's dark mode setting. Fluid Checkout PRO uses the wide layout on the thank you page with XStore and connects XStore's header cart to the Fluid Checkout side cart when XStore Core is active. The PRO side cart is off by default. This page describes the released behaviour of version 5.1.1.

We recommend that you check the checkout, cart and thank you page on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- With the theme's header and footer, Lite adds the theme's container class to the checkout content.
- Lite uses the theme's background color for the checkout body.
- Lite turns off the theme's advanced cart and checkout layout while the plugin is active.

Fields, buttons and dark mode (Lite):

- Lite sets the checkout field height and left padding for this theme.
- Lite takes the field border color and the primary and secondary button colors, including hover colors, from the theme.
- Lite reads the theme's dark styles option and applies the plugin's dark mode styles.
- Lite adjusts the padding of Select2 dropdowns.

![Checkout with the theme active, in light mode.](./img/xstore-checkout-light.webp)

![Checkout with the theme active, in dark mode.](./img/xstore-checkout-dark.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, fields, buttons and dark mode | Yes | Same, PRO includes all Lite features |
| Cart page layout | No dedicated cart changes | Same layout changes as on the checkout, and reuses the Lite dropdown styles |
| Thank you page | No dedicated changes | Uses the wide layout for order details |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. When on, PRO styles the side cart items and checkout button, and hides the theme's header mini cart panel |
| XStore Core plugin | No dedicated code | The PRO side cart is off by default. When it is on, the theme's header cart opens the side cart |

## Thank you page and the wide layout (PRO)

PRO uses the wide layout for order details on the thank you page with this theme. The wide layout is still skipped if order received sidebar sections are registered.

The setting "Use wide layout on thank you page" is in WP Admin > Fluid Checkout > Settings > "Thank you" > "Order details layout". It is off by default. With this theme, PRO uses the wide layout even when this setting is off.

For more about this page, see [Thank you page](https://fluidcheckout.com/docs/feature-thank-you-page/).

![Thank you page with the theme active, with PRO.](./img/xstore-pro-thank-you-page.webp)

## Side cart and the theme's header cart (PRO)

The side cart is a PRO feature and is off by default. Its setting, "Enable the side cart drawer", is in WP Admin > Fluid Checkout > Settings > "Cart" > "Side cart".

When the PRO side cart is on, PRO styles its items and checkout button, and hides the theme's header mini cart panel. The PRO side cart is off by default.

Opening the side cart from the theme's header cart requires the XStore Core plugin. The PRO side cart is off by default. When this theme and the side cart are active, the XStore Core compatibility code:

- Disables the theme's dropdown and off canvas mini cart.
- Keeps the cart icon and count.
- Makes the header cart open the side cart.

For more about this feature, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/). The PRO side cart is off by default.

![Side cart opened from the theme's header cart, with PRO and XStore Core active. The PRO side cart is off by default.](./img/xstore-pro-side-cart.webp)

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

## Known issues

- Thank you page wide layout: in version 5.1.1, with PRO, this theme uses the wide layout on the thank you page, even when "Use wide layout on thank you page" is off. Check the thank you page on a staging site before going live.
- Side cart and the header cart: opening the side cart from the theme's header cart requires the XStore Core plugin. The PRO side cart is off by default. Check the header cart on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the XStore theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for XStore since Lite 3.0.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for XStore since PRO 2.0.3.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Does the checkout follow the theme's dark mode?

Yes. Lite reads the theme's dark styles option and applies the plugin's dark mode styles.

### Does the theme's header cart open the side cart?

With PRO, the side cart on, and XStore Core active, the theme's header cart opens the side cart. The side cart is off by default.

### Which layout does PRO use on the thank you page with this theme?

PRO uses the wide layout for order details. In version 5.1.1, it uses this layout even when "Use wide layout on thank you page" is off. Check the thank you page on a staging site before going live.

### Is there a right-to-left build of the styles for this theme?

Lite has no separate right-to-left source build of its main stylesheet for this theme. PRO has right-to-left builds for the cart and side cart styles. The PRO side cart is off by default.
