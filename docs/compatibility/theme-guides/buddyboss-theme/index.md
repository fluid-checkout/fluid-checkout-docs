---
title: "BuddyBoss Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for BuddyBoss Theme. See how Lite adapts checkout fields and the order summary, and what PRO adds for My Account."
sidebar_label: "BuddyBoss Theme"
slug: /themes/buddyboss-theme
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
        "name": "Is compatibility with BuddyBoss Theme included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for BuddyBoss Theme since Lite 3.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BuddyBoss Theme since PRO 2.1.0."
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
        "name": "When does the My Account dashboard change?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "The Address Book is off by default. To turn it on, go to WP Admin > Fluid Checkout > Settings, open \"Address book\", and select \"Enable the address book feature\". PRO then replaces the My Account dashboard. The PRO dashboard keeps the greeting and up to three recent orders and omits the theme's address list."
        }
      },
      {
        "@type": "Question",
        "name": "Can a theme template override the My Account dashboard provided by PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default."
        }
      },
      {
        "@type": "Question",
        "name": "Are there right-to-left styles for this theme?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Neither Lite nor PRO has a separate right-to-left stylesheet for this theme. Both load the normal stylesheets."
        }
      },
      {
        "@type": "Question",
        "name": "How do I keep the theme's own My Account dashboard?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Leave the PRO Address Book off, which is the default. While the Address Book is off, PRO does not replace the theme's My Account dashboard."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with BuddyBoss Theme for WooCommerce

Fluid Checkout has compatibility code for BuddyBoss Theme, available since Lite 3.1.0. Fluid Checkout adapts checkout fields, dropdowns and the order summary to BuddyBoss Theme. Fluid Checkout PRO adds styles for the cart and order pages with BuddyBoss Theme, and replaces the My Account dashboard when the Address Book is enabled. The Address Book is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Form fields (Lite): Lite sets the field height and left padding, uses the theme's input corner radius, uses the theme's primary color as the field accent, and adjusts dropdowns, checkboxes and checkbox focus styles.

Payment and order summary (Lite): Lite makes the payment methods background transparent, uses the theme's button color for the disabled place order button and uses the theme's text color in the order summary.

Theme script (Lite): Lite stops loading the theme's WooCommerce script on the checkout page. That script remains loaded on the order received and order pay pages.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout fields and a dropdown with the theme active.](./img/checkout-fields.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout fields, payment methods and order summary | Yes | Same, PRO includes all Lite features |
| Theme script | Stops loading it on the checkout page | Also stops loading it on the PRO cart page and when the cart updates |
| Cart, address and order pages | No dedicated styles | Removes the border and background of the cart content area and adjusts the shipping calculator, dropdowns, cart totals and order details |
| My Account dashboard | Keeps the theme's own dashboard | The Address Book is off by default. When it is on, PRO replaces the dashboard with a version that keeps the greeting and up to three recent orders and omits the theme's address list |

## Cart page and My Account in PRO

PRO removes the border and background of the cart content area and adjusts the shipping calculator, dropdowns, cart totals and order details. It also aligns the Address Book checkbox for saving an address.

The Address Book is off by default. When it is enabled, PRO replaces the My Account dashboard with its own version. This version keeps the greeting and up to three recent orders, and omits the theme's address list. While the Address Book is off, PRO does not replace the theme's My Account dashboard.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![PRO cart with the shipping calculator and the theme active.](./img/pro-cart-shipping-calculator.webp)

![PRO My Account dashboard with the Address Book on and the theme active.](./img/pro-my-account.webp)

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

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Cart" | "Enable cart page optimizations" | On |
| "Address book" | "Enable the address book feature" | Off |
| "Thank you" | "Enable thank you page and order details optimizations" | On |

For the checkout header and footer, set "Checkout template", as described under Checkout header and footer above. With PRO, this setting also affects the order received page and the order pay page.

Before going live: on a staging site, check the checkout fields, dropdowns and order summary. With PRO, check the cart and order details, and check the My Account dashboard with the Address Book off and on. The Address Book is off by default. If you use a customized My Account dashboard, check it after you enable the Address Book.

## Known issues

- My Account dashboard: with the Address Book on, the PRO dashboard omits the theme's address list. The Address Book is off by default. Check the My Account dashboard on a staging site before going live.
- Dark mode: the dedicated compatibility code for this theme has no separate dark mode rules. Check the checkout colors on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with BuddyBoss Theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for BuddyBoss Theme since Lite 3.1.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for BuddyBoss Theme since PRO 2.1.0.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### When does the My Account dashboard change?

The Address Book is off by default. To turn it on, go to WP Admin > Fluid Checkout > Settings, open "Address book", and select "Enable the address book feature". PRO then replaces the My Account dashboard. The PRO dashboard keeps the greeting and up to three recent orders and omits the theme's address list.

### Can a theme template override the My Account dashboard provided by PRO?

Only if a developer enables the fc_override_template_with_theme_file filter, which is off by default.

### Are there right-to-left styles for this theme?

Neither Lite nor PRO has a separate right-to-left stylesheet for this theme. Both load the normal stylesheets.

### How do I keep the theme's own My Account dashboard?

Leave the PRO Address Book off, which is the default. While the Address Book is off, PRO does not replace the theme's My Account dashboard.
