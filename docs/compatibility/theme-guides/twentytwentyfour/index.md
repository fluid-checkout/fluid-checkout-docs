---
title: "Twenty Twenty-Four Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Twenty Twenty-Four. See how Lite and PRO adjust checkout buttons, form fields, the cart and order pages."
sidebar_label: "Twenty Twenty-Four"
slug: /themes/twentytwentyfour
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Twenty Twenty-Four theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-Four since Lite 4.0.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-Four since PRO 3.0.5."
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
      "name": "Which checkout buttons use the theme's button styles?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite applies the theme's button styles to the next step button, \"Save changes\", the apply coupon button, \"Log in\" and the order summary continue button. You can also change button styles yourself. See Customize button styles."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO change on the cart page with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the cart page feature is enabled, PRO applies the theme's button styles to the cart shipping calculator, continue and product loop add to cart buttons. It also adjusts cart notices, content width, links and spacing. \"Enable cart page optimizations\" is on by default."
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
      "name": "Does the place order button use the theme's button styles?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The place order button does not receive the theme class through the filters that add it to the other checkout buttons. You can change button styles yourself. See Customize button styles."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Twenty Twenty-Four Theme for WooCommerce

Fluid Checkout has compatibility code for the WordPress theme Twenty Twenty-Four, available since Lite 4.0.5. Lite applies Twenty Twenty-Four's button styles to checkout buttons and adjusts form fields and dropdowns. Fluid Checkout PRO adds matching changes for the cart, Address Book, order pay and thank you pages. This page describes the released behaviour of version 5.1.1.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

On the checkout, Lite applies the theme's button styles to these buttons:

- Next step button
- "Save changes"
- Apply coupon button
- "Log in"
- Order summary continue button

To change button styles yourself, see [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

Lite sets the checkout field height and left padding for this theme. Lite also styles the Tom Select and Select2 dropdowns with the WooCommerce form colors, borders and corners.

The Lite styles also remove top spacing from the first payment description and privacy policy text, remove the border around the Stripe payment form on the add payment method page, and set order summary labels to normal font weight.

![Desktop checkout with the theme active.](./img/twentytwentyfour-checkout-desktop.webp)

![Mobile checkout with the theme active.](./img/twentytwentyfour-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout buttons, fields and dropdowns | Applies the theme button styles and adjusts fields and dropdowns | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Applies the theme button styles to cart buttons and adjusts cart styles |
| Address Book | No dedicated changes | Applies the theme button styles to the add, save and cancel buttons |
| Order pay page | No dedicated styles | Reuses payment method styles and sets order summary labels to normal font weight |
| Thank you and view order pages | No dedicated order styles | Applies the theme button styles to order action buttons, and adjusts the thank you page layout and spacing |

## Cart, Address Book and order pages in PRO

PRO adds the theme button styles to these buttons:

- Cart shipping calculator, continue and product loop add to cart buttons, when "Enable cart page optimizations" is on
- Address Book add, save and cancel buttons
- Order action buttons on the order received and view order pages, when "Enable thank you page and order details optimizations" is on

On the cart page, PRO hides empty notice wrappers and removes the maximum width of the WooCommerce content. It also removes underlines from product and cross sell links, adds spacing to cross sell buttons, and adjusts the typography of the cart shipping methods and the proceed to checkout button.

In the Address Book, PRO displays the cancel link so its height matches the save button.

On the thank you page, PRO adjusts the layout, customer details and payment method spacing.

For details on these pages, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/), [Address Book](https://fluidcheckout.com/docs/feature-address-book/) and [Thank you page](https://fluidcheckout.com/docs/feature-thank-you-page/).

![Optimized cart page with the theme active, with PRO.](./img/twentytwentyfour-pro-cart-page.webp)

![Thank you page with the theme active, with PRO.](./img/twentytwentyfour-pro-thank-you-page.webp)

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

These settings in WP Admin > Fluid Checkout > Settings control the PRO optimizations for these pages:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Thank you" | "Enable thank you page and order details optimizations" | On |
| "Address book" | "Enable the address book feature" | Off |

## Known issues

- PRO cart page and notices: in version 5.1.1, on block themes such as this one, the PRO cart page could be squeezed beside notices, for example after adding a product to the cart. Check the cart page on a staging site before going live.
- Side cart: the side cart is a PRO feature and is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Twenty Twenty-Four theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-Four since Lite 4.0.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-Four since PRO 3.0.5.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### Which checkout buttons use the theme's button styles?

Lite applies the theme's button styles to the next step button, "Save changes", the apply coupon button, "Log in" and the order summary continue button. You can also change button styles yourself. See [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

### What does PRO change on the cart page with this theme?

When the cart page feature is enabled, PRO applies the theme's button styles to the cart shipping calculator, continue and product loop add to cart buttons. It also adjusts cart notices, content width, links and spacing. "Enable cart page optimizations" is on by default.

### How do I keep the theme's header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".

### Does the place order button use the theme's button styles?

The place order button does not receive the theme class through the filters that add it to the other checkout buttons. You can change button styles yourself. See [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).
