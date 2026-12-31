---
title: "Uncode Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Uncode. See how Lite follows the theme's width and dark color scheme, and what PRO adds for the cart and orders."
sidebar_label: "Uncode"
slug: /themes/uncode
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Uncode theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Uncode since Lite 3.2.6. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Uncode since PRO 2.2.4."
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
      "name": "When does the checkout use the theme's containers?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the checkout uses the theme's header and footer. The default \"Checkout template\" is \"Distraction free header and footer\". This setting changes the checkout only."
      }
    },
    {
      "@type": "Question",
      "name": "Does the checkout support the theme's dark color scheme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, when the theme's general style is dark. The theme's general dark style enables Fluid Checkout dark mode and makes primary buttons white. A dark color scheme set only for one page does not turn on Fluid Checkout dark mode."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite has a right-to-left stylesheet for this theme. PRO has a right-to-left stylesheet for the cart page."
      }
    },
    {
      "@type": "Question",
      "name": "How do I turn on the Address Book changes for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "In WP Admin > Fluid Checkout > Settings, under \"Address book\", turn on the PRO setting \"Enable the address book feature\". It is off by default. PRO then styles the add, save and cancel buttons of the Address Book on account pages and styles the address form."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Uncode Theme for WooCommerce

Fluid Checkout has compatibility code for the Uncode theme by Undsgn, available since Lite 3.2.6. Fluid Checkout follows Uncode's content width and dark color scheme, and styles buttons and fields to match Uncode. Fluid Checkout PRO adapts its cart, order details and Address Book to Uncode. The Address Book is off by default.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout with the theme header (Lite):

- Lite wraps the checkout in the theme's containers, which follow the page's or the theme's global width, custom width and color scheme.
- The sticky progress bar and order summary follow the theme's sticky menu. They use the theme's desktop sticky menu setting on screens 960 pixels wide or wider, and its mobile sticky menu setting on screens up to 959 pixels wide.

Buttons and fields (Lite):

- Buttons use the theme's button font size, weight and text transformation.
- Primary buttons are dark, or white when the theme's general style is dark.
- Fields are styled to match the theme.

Dark mode (Lite): the theme's general dark style enables Fluid Checkout dark mode.

Checkout order review (Lite): Lite removes the theme's custom markup for the order button and prices, and the theme's activation of product thumbnails in the checkout order review.

Select dropdowns (Lite): on checkout pages, Lite prevents the theme from removing the Select2 dropdown styles. On other pages, it does the same when WP Admin > Fluid Checkout > Settings > Tools > Utilities > "Enhanced select fields" is on. This setting is off by default.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). Related guides: [Impreza](https://docs.fluidcheckout.com/compatibility/themes/impreza/) and [The7](https://docs.fluidcheckout.com/compatibility/themes/the7/).

![Checkout with the theme's header and footer.](./img/uncode-checkout-theme-header.webp)

![Checkout with the theme's dark color scheme.](./img/uncode-checkout-dark.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky elements, buttons, fields and dark mode | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | Uses the same theme containers and sticky positioning on the cart when it shows the theme header. Styles cart cross sell prices with the theme's accent color |
| Order details | No dedicated order styles | When order details optimizations are on, removes the theme's activation of product thumbnails and adds styles for order details |
| Address Book | No dedicated Address Book styles | The Address Book is off by default. PRO styles its add, save and cancel buttons on account pages and styles the address form |

## Cart page, order details and Address Book in PRO

When the PRO cart uses the theme's header and footer, PRO uses the same theme containers and sticky positioning as the checkout. PRO styles cart cross sell prices with the theme's accent color.

When "Enable thank you page and order details optimizations" is on, PRO removes the theme's activation of product thumbnails in order details. PRO also adds styles for order details.

The Address Book is off by default. PRO applies the theme's button styling to the add, save and cancel buttons of the Address Book on account pages, and styles the address form.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with the theme active, with PRO.](./img/uncode-pro-cart-page.webp)

![Address Book on the account page with the theme active, with PRO.](./img/uncode-pro-address-book.webp)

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
| "Thank you" | "Enable thank you page and order details optimizations" | On |
| "Address book" | "Enable the address book feature" | Off |

WP Admin > Fluid Checkout > Settings > Tools > Utilities > "Enhanced select fields" is off by default. The checkout keeps the Select2 dropdown styles whether this setting is on or off.

The theme container and sticky element changes apply only when the checkout or cart uses the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

Before going live: On a staging site, check the checkout with the theme's header and footer in light and dark mode, on screens wider and narrower than 960 pixels, and with any custom page width. With PRO, place a test order and check the product thumbnails in order details.

## Known issues

- Dark mode: Fluid Checkout dark mode follows the theme's general color scheme. A dark color scheme set only for one page is applied to the theme's container, but does not turn on Fluid Checkout dark mode. Check the checkout on a staging site before going live.
- Primary buttons: Fluid Checkout uses fixed dark or white colors for primary buttons, based on the theme's light or dark style. It does not use a custom accent color from the theme for these buttons. Check the buttons on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Uncode theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Uncode since Lite 3.2.6. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Uncode since PRO 2.2.4.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### When does the checkout use the theme's containers?

When the checkout uses the theme's header and footer. The default "Checkout template" is "Distraction free header and footer". This setting changes the checkout only.

### Does the checkout support the theme's dark color scheme?

Yes, when the theme's general style is dark. The theme's general dark style enables Fluid Checkout dark mode and makes primary buttons white. A dark color scheme set only for one page does not turn on Fluid Checkout dark mode.

### Are there right-to-left styles for this theme?

Yes. Lite has a right-to-left stylesheet for this theme. PRO has a right-to-left stylesheet for the cart page.

### How do I turn on the Address Book changes for this theme?

In WP Admin > Fluid Checkout > Settings, under "Address book", turn on the PRO setting "Enable the address book feature". It is off by default. PRO then styles the add, save and cancel buttons of the Address Book on account pages and styles the address form.
