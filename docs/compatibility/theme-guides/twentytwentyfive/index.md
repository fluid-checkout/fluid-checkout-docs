---
title: "Twenty Twenty-Five Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Twenty Twenty-Five. See how Lite and PRO adjust checkout buttons, form fields, layout and the cart for this theme."
sidebar_label: "Twenty Twenty-Five"
slug: /themes/twentytwentyfive
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Twenty Twenty-Five theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-Five since Lite 4.0.6. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-Five since PRO 3.0.6."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme is active. There is no admin setting that turns it on or off."
      }
    },
    {
      "@type": "Question",
      "name": "Which checkout buttons use the theme's button styles?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite applies the theme's button styles to the next step button, \"Save changes\", the apply coupon button and \"Log in\". You can also change button styles yourself. See Customize button styles."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO change on the cart page with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "PRO applies the theme's button styles to the shipping calculator button and to add to cart buttons on the optimized cart page. It also adjusts cart text, links and spacing. These changes require \"Enable cart page optimizations\", which is on by default."
      }
    },
    {
      "@type": "Question",
      "name": "How do I keep the theme's header and footer on the checkout page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Checkout\", and set \"Checkout template\" to \"Theme's header and footer\". The default is \"Distraction free header and footer\"."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Twenty Twenty-Five Theme for WooCommerce

Fluid Checkout has compatibility code for the WordPress theme Twenty Twenty-Five by The WordPress Team, available since Lite 4.0.6. Lite applies the theme's button styles to checkout buttons and adjusts form fields and layout. Fluid Checkout PRO adds matching changes for the cart, order pay and thank you pages. This page describes the released behaviour of version 5.1.1.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme is active. There is no admin setting that turns this compatibility on or off.

On the checkout, Lite applies the theme's button styles to these buttons:

- Next step button
- "Save changes"
- Apply coupon button
- "Log in"

To change the style of the place order button yourself, see [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

Lite sets the checkout field height, font size and left padding for this theme.

![Desktop checkout with the theme active.](./img/twentytwentyfive-checkout-desktop.webp)

## Checkout layout and dropdown styles

The Lite styles for this theme make these changes:

- Remove the maximum width of the WooCommerce content.
- Add side padding to the theme's padded areas.
- Hide empty notice wrappers.
- Adjust spacing for payment method descriptions and privacy policy text.
- Set order summary labels to normal font weight.
- Remove the border around the Stripe payment form on the add payment method page.
- Keep header navigation submenus above other elements.

Lite also styles the Tom Select and Select2 dropdowns on the checkout and the edit address page to match the WooCommerce form colors, borders and corners. The edit address styles include a separate right-to-left version.

![Mobile checkout with the theme active.](./img/twentytwentyfive-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout buttons, fields, layout and dropdowns | Applies the theme button styles and adjusts fields, layout and dropdowns | Same, PRO includes all Lite features |
| Cart page | No dedicated styles | Applies the theme button styles to cart buttons and adjusts cart styles |
| Address Book | No dedicated changes | Applies the theme button styles to the add, save and cancel buttons |
| Order pay page | No dedicated styles | Sets order summary labels to normal font weight |
| Thank you and view order pages | No dedicated order styles | Applies the theme button styles to order action buttons, and adjusts customer details on the thank you page |
| Edit address page | Styles Tom Select and Select2 dropdowns | Same dropdown styles |

## Cart, Address Book and order pages in PRO

PRO adds the theme button styles to these buttons:

- Address Book add, save and cancel buttons
- Cart shipping calculator button
- Add to cart buttons for product loops on the optimized cart page
- Order action buttons on the order received and view order pages

On the cart page, PRO sets the shipping method font weight to normal and removes underlines from product links and cross sell links. It also adds spacing to cross sell buttons and sets the proceed to checkout button font size to match the place order button.

On the order pay page, PRO sets order summary labels to normal font weight.

On the thank you page, PRO adjusts the spacing of the customer email, phone and payment method details, and makes customer detail headings bold.

For details on these pages, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/), [Address Book](https://fluidcheckout.com/docs/feature-address-book/) and [Thank you page](https://fluidcheckout.com/docs/feature-thank-you-page/).

![Optimized cart page with the theme active, with PRO.](./img/twentytwentyfive-pro-cart-page.webp)

![Thank you page with the theme active, with PRO.](./img/twentytwentyfive-pro-thank-you-page.webp)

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
| "Order pay" | "Enable order pay page optimizations" | On |

"Enable cart page optimizations" is required for the PRO cart button changes and cart styles. "Enable thank you page and order details optimizations" is required for the PRO order action button changes and order received styles.

To change button styles yourself, see [Customize button styles](https://fluidcheckout.com/docs/customize-button-styles/).

## Known issues

- PRO cart page and notices: in version 5.1.1, on block themes such as this one, the PRO cart page could be squeezed beside notices, for example after adding a product to the cart. Check the cart page on a staging site before going live.
- Side cart: the side cart is a PRO feature and is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Twenty Twenty-Five theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Twenty Twenty-Five since Lite 4.0.6. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Twenty Twenty-Five since PRO 3.0.6.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme is active. There is no admin setting that turns it on or off.

### Which checkout buttons use the theme's button styles?

Lite applies the theme's button styles to the next step button, "Save changes", the apply coupon button and "Log in". You can also change button styles yourself. See Customize button styles.

### What does PRO change on the cart page with this theme?

PRO applies the theme's button styles to the shipping calculator button and to add to cart buttons on the optimized cart page. It also adjusts cart text, links and spacing. These changes require "Enable cart page optimizations", which is on by default.

### How do I keep the theme's header and footer on the checkout page?

Go to WP Admin > Fluid Checkout > Settings, open "Checkout", and set "Checkout template" to "Theme's header and footer". The default is "Distraction free header and footer".
