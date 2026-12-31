---
title: "Hello Elementor Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Hello Elementor theme. See the checkout container, field styles, the PRO cart page and the Elementor setup."
sidebar_label: "Hello Elementor"
slug: /themes/hello-elementor
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Hello Elementor theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Hello Elementor theme. Lite adjusts the checkout container and the field styles for Hello Elementor, and PRO adjusts the container on the optimized cart page."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work when the checkout page is built with Elementor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Elementor compatibility doc explains a known layout issue when the checkout form is added with the Elementor Text Editor widget, and how to fix it with the Shortcode widget. See Compatibility with plugin Elementor for the steps."
      }
    },
    {
      "@type": "Question",
      "name": "Should I use the checkout shortcode or the Checkout Block with Elementor?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The Elementor compatibility doc recommends adding the checkout form with the Elementor Shortcode widget and the shortcode [woocommerce_checkout]. If you use the Checkout Block inside Elementor, check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How do I match Fluid Checkout colors to my Hello Elementor styles?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite sets the field height, left padding, border radius and border color for Hello Elementor. Check the Hello Elementor colors and typography on the checkout on a staging site before going live. To change checkout colors, see Design editor and Customize colors."
      }
    },
    {
      "@type": "Question",
      "name": "Does Hello Elementor need Fluid Checkout PRO or does Lite work too?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes the checkout container and field style changes for Hello Elementor. PRO adds the container change on the optimized cart page."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Hello Elementor Theme for WooCommerce

Fluid Checkout has compatibility code for the Hello Elementor theme by Elementor Team. Lite adjusts the checkout container and the field styles for Hello Elementor. PRO adjusts the container on the optimized cart page. This page covers what the compatibility code does, the difference between Lite and PRO, and how to add the checkout form to a page built with Elementor.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with the Hello Elementor theme

The Hello Elementor compatibility code loads when Hello Elementor is the active theme or the parent of the active child theme, as long as the parent theme folder keeps the slug `hello-elementor`.

Hello Elementor is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

Checkout container and content section (Lite):

- Content section: when "Theme's header and footer" is selected, Lite adds the Hello Elementor class  `site-main`  to the checkout content section. With the default "Distraction free header and footer", it does not.
- On screens smaller than tablet, the checkout content section with  `site-main`  gets left and right padding.

Field styles (Lite): Lite sets the field height, left padding, border radius and border color for Hello Elementor.

Cart page (PRO): when the optimized cart page shows the theme header and footer, PRO removes `site-main` from the cart wrapper and adds `site-main` to the cart content section. PRO also has styles for the cart page and the order details.

![Desktop checkout with the Hello Elementor theme, showing the checkout steps and the order summary.](./img/hello-elementor-checkout-desktop.webp)

![Mobile checkout with the Hello Elementor theme.](./img/hello-elementor-checkout-mobile.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout container and field styles | Adds `site-main` with the theme header and footer, sets the field styles | Same, from Lite code |
| Cart page container | Not part of Lite | Moves `site-main` to the cart content section when the theme header and footer are shown |
| Elementor PRO | Replaces the Elementor PRO checkout page widget with its own version, and turns off the checkout page template on the Elementor PRO custom order received page | Has its own Elementor PRO compatibility code for the cart |
| Child themes | A child theme of Hello Elementor gets the Hello Elementor compatibility code | Same |
| Setting specific to Hello Elementor | None | None |

## Adding the checkout to a page built with Elementor

The Hello Elementor compatibility code does not change how Elementor places the checkout form. The Elementor compatibility doc explains a known layout issue when the checkout form is added to a page with the Elementor Text Editor widget. To avoid it, add the checkout form with the Elementor Shortcode widget and the shortcode `[woocommerce_checkout]`, and the cart form with `[woocommerce_cart]`.

When Elementor PRO is active, Lite replaces the Elementor PRO checkout page widget with its own version. Lite also turns off the checkout page template on the Elementor PRO custom order received page.

If you use the Checkout Block inside Elementor, check it on a staging site before going live.

See [Compatibility with plugin Elementor](https://docs.fluidcheckout.com/compatibility/plugins/elementor/) for the steps. For the Checkout Block, see [Checkout Block replacement](https://fluidcheckout.com/docs/feature-checkout-block-replacement/).

![Elementor editor with the checkout page using the Shortcode widget and the checkout shortcode.](./img/hello-elementor-elementor-shortcode-widget.webp)

## Checkout header and footer

The "Checkout template" setting in WP Admin > Fluid Checkout > Settings controls the header and footer on the checkout page. It has two options:

- "Distraction free header and footer" (default)
- "Theme's header and footer"

Choose "Theme's header and footer" to keep the Hello Elementor header and footer on the checkout page. Check how the Hello Elementor header and footer look on the checkout page on a staging site before going live.

## Colors and buttons

Lite sets the field height, left padding, border radius and border color for Hello Elementor. Check the Hello Elementor colors, typography and buttons on the checkout on a staging site before going live.

To change checkout colors and button styles, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

## Recommended settings

There is no setting specific to Hello Elementor. The Hello Elementor compatibility code runs automatically.

To keep the Hello Elementor header and footer on the checkout page:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Set "Checkout template" to "Theme's header and footer".
3. Save the changes.

## Known issues

- Checkout Block inside Elementor: if you use the Checkout Block inside Elementor, check it on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/)

## Frequently asked questions

### Is Fluid Checkout compatible with the Hello Elementor theme?

Fluid Checkout has compatibility code for the Hello Elementor theme. Lite adjusts the checkout container and the field styles for Hello Elementor, and PRO adjusts the container on the optimized cart page.

### Does Fluid Checkout work when the checkout page is built with Elementor?

The Elementor compatibility doc explains a known layout issue when the checkout form is added with the Elementor Text Editor widget, and how to fix it with the Shortcode widget. See [Compatibility with plugin Elementor](https://docs.fluidcheckout.com/compatibility/plugins/elementor/) for the steps.

### Should I use the checkout shortcode or the Checkout Block with Elementor?

The Elementor compatibility doc recommends adding the checkout form with the Elementor Shortcode widget and the shortcode \[woocommerce\_checkout\]. If you use the Checkout Block inside Elementor, check it on a staging site before going live.

### How do I match Fluid Checkout colors to my Hello Elementor styles?

Lite sets the field height, left padding, border radius and border color for Hello Elementor. Check the Hello Elementor colors and typography on the checkout on a staging site before going live. To change checkout colors, see [Design editor](https://fluidcheckout.com/docs/feature-design-editor/) and [Customize colors](https://fluidcheckout.com/docs/customize-colors/).

### Does Hello Elementor need Fluid Checkout PRO or does Lite work too?

Lite includes the checkout container and field style changes for Hello Elementor. PRO adds the container change on the optimized cart page.
