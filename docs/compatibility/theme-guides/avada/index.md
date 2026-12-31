---
title: "Avada Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Avada theme and Avada Builder. See the Avada dropdown styles, sticky header, PRO cart and side cart buttons."
sidebar_label: "Avada"
slug: /themes/avada
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Avada theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Avada theme and for Avada Builder. Lite removes the Avada checkout wrappers, turns off Avada dropdown styles on the checkout, and sets field and button styles from Avada colors. PRO uses Avada cart templates on the optimized cart page."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Avada Builder checkout elements?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Avada Builder compatibility code covers only button colors and design. There is no code for the Avada Builder checkout elements. Check these elements with the checkout on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How does the optimized cart page work with the Avada cart template?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO and the optimized cart page on, the cart uses Avada cart templates for the proceed to checkout button and the shipping calculator. The Avada cart table wrappers are removed, and the proceed to checkout button uses the Avada button classes."
      }
    },
    {
      "@type": "Question",
      "name": "Do Fluid Checkout buttons use the Avada button style?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Partly. The secondary button colors come from the Avada button colors. With Avada Builder, the primary buttons use the Avada button colors and design. With PRO, the proceed to checkout button on the optimized cart page and, when the side cart is on, the side cart buttons use the Avada button classes. The side cart is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Does Avada need Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the Avada checkout markup, dropdown styles, field and button styles, sticky header handling and the Avada Builder button colors and design. PRO adds the Avada cart templates, the Avada button classes on cart buttons and, when the side cart is on, on side cart buttons, and the order received page change. The side cart is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Avada Theme for WooCommerce

Fluid Checkout has compatibility code for the Avada theme and for Avada Builder. Lite removes the Avada checkout wrappers, turns off Avada dropdown styles on the checkout, and sets field and button styles from Avada colors. PRO uses Avada cart templates on the optimized cart page and adds Avada button classes to cart buttons and, when the side cart is on, to side cart buttons. The side cart is off by default. With Avada Builder, the buttons use the Avada button colors and design. This page covers what the compatibility code does and the difference between Lite and PRO.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with Avada and Avada Builder

The Avada compatibility code loads when Avada is the active theme or the parent of the active child theme, as long as the parent theme folder keeps the slug `Avada`.

Avada (including Avada Builder) is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

Avada checkout markup (Lite):

- Lite removes the wrappers that Avada adds around the checkout, and the Avada billing and shipping wrappers.
- Lite removes the Avada move of the coupon form.
- Lite removes the Avada order notes filter.

Dropdown styles (Lite): Lite turns off the Avada dropdown styles on the checkout page and on the My Account edit address page.

Field and button styles (Lite):

- Lite sets the field height, border radius and left padding for Avada.
- The field border, text and background colors come from the Avada form colors.
- The secondary button colors come from the Avada button colors.
- Styles also adjust the content area, payment and shipping methods, steps, order summary and Select2 fields.

![Desktop checkout with the Avada theme, showing the checkout steps and the order summary.](./img/avada-checkout-desktop.webp)

![Mobile checkout with the Avada theme.](./img/avada-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Avada checkout markup, dropdown styles, field and button styles | Yes | Same, from Lite code |
| Sticky header | Keeps the sticky progress bar and order summary below the Avada sticky header, with the theme header and footer | Same for the sticky cart sidebar |
| Cart page | Not part of Lite | Uses Avada cart templates, removes the Avada cart table wrappers, and adds `container` to the cart content section with the theme header and footer |
| Side cart buttons | Not part of Lite | With the side cart on, adds the Avada button classes to the side cart buttons. The side cart is off by default. |
| Order received page | Not part of Lite | Removes the Avada order details output on the order received and view order pages, when the PRO order received page is on |
| Avada Builder | Turns on the button color and design styles, and uses the Avada button colors and design and the Avada Builder accent colors | No separate Avada Builder code |
| Setting specific to Avada | None | None |

## Avada cart page template and the optimized cart page (PRO)

When the optimized cart page is on, PRO uses Avada cart templates for the proceed to checkout button and the shipping calculator. The proceed to checkout template removes the cart update button and uses the Avada button classes. PRO also removes the Avada cart table wrappers and replaces the Avada proceed to checkout output with its own template.

When the optimized cart page shows the theme header and footer, PRO adds the Avada class `container` to the cart content section.

For the cart page settings, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the Avada theme, showing the proceed to checkout button with the Avada button style, with PRO active.](./img/avada-pro-cart-page-buttons.webp)

## Avada button styles on cart and side cart buttons

On the optimized cart page, the proceed to checkout button uses the Avada button classes.

The side cart is a PRO feature and is off by default. When the PRO side cart is on, PRO adds the Avada button classes to these buttons:

- Proceed to checkout
- View cart
- Empty cart
- Coupon apply
- Cross sell add to cart

For the side cart settings, see [Side cart](https://fluidcheckout.com/docs/feature-side-cart/).

## Sticky order summary and the Avada sticky header

When the checkout shows the theme header and footer, Lite keeps the sticky progress bar and the sticky order summary below the Avada sticky header. For the Avada header layouts v4 and v5, it uses the secondary main menu. For other header layouts, it uses the header.

PRO does the same for the sticky cart sidebar on the optimized cart page.

Check how the sticky progress bar and order summary sit below each Avada header layout on a staging site before going live.

## Avada Builder

The Avada Builder compatibility code is in Lite and covers button colors and design:

- It turns on the button color and design styles.
- It maps the primary button colors, height, font size, font weight, border width and border radius to the Avada button settings.
- It sets the success and danger accent colors from the Avada Builder settings.

There is no code for the Avada Builder checkout elements, such as the Checkout Form, Checkout Billing and Checkout Order Review elements. Check these elements with the checkout on a staging site before going live.

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Avada header and footer on the checkout page. Check how the Avada header and footer look on the checkout page on a staging site before going live.

## Colors and buttons

The field colors come from the Avada form colors, and the secondary button colors come from the Avada button colors. With Avada Builder, the primary buttons use the Avada button colors and design.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/).

## Recommended settings

There is no setting specific to Avada or Avada Builder. The compatibility code runs automatically.

To keep the Avada header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Avada Builder checkout elements: there is no code for them. Check them with the checkout on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/)

## Frequently asked questions

### Is Fluid Checkout compatible with the Avada theme?

Fluid Checkout has compatibility code for the Avada theme and for Avada Builder. Lite removes the Avada checkout wrappers, turns off Avada dropdown styles on the checkout, and sets field and button styles from Avada colors. PRO uses Avada cart templates on the optimized cart page.

### Does Fluid Checkout work with Avada Builder checkout elements?

The Avada Builder compatibility code covers only button colors and design. There is no code for the Avada Builder checkout elements. Check these elements with the checkout on a staging site before going live.

### How does the optimized cart page work with the Avada cart template?

With PRO and the optimized cart page on, the cart uses Avada cart templates for the proceed to checkout button and the shipping calculator. The Avada cart table wrappers are removed, and the proceed to checkout button uses the Avada button classes.

### Do Fluid Checkout buttons use the Avada button style?

Partly. The secondary button colors come from the Avada button colors. With Avada Builder, the primary buttons use the Avada button colors and design. With PRO, the proceed to checkout button on the optimized cart page and, when the side cart is on, the side cart buttons use the Avada button classes. The side cart is off by default.

### Does Avada need Fluid Checkout PRO or does Lite work too?

Lite includes the Avada checkout markup, dropdown styles, field and button styles, sticky header handling and the Avada Builder button colors and design. PRO adds the Avada cart templates, the Avada button classes on cart buttons and, when the side cart is on, on side cart buttons, and the order received page change. The side cart is off by default.
