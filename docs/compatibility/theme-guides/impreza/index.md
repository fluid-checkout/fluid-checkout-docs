---
title: "Impreza Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Impreza. See how Lite adapts the checkout layout and fields, and what PRO adds for the cart and Split design template."
sidebar_label: "Impreza"
slug: /themes/impreza
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Impreza theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Impreza since Lite 1.4.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Impreza since PRO 2.1.6."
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
        "text": "When the checkout uses the theme's header and footer. The default \"Checkout template\" is \"Distraction free header and footer\"."
      }
    },
    {
      "@type": "Question",
      "name": "What determines the space above the checkout content?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When the checkout uses the theme's header and footer, the content gets top padding from the theme's header height."
      }
    },
    {
      "@type": "Question",
      "name": "Does the distraction free checkout show the theme's custom CSS?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, when UpSolution Core is active and the theme's asset optimization is off. Lite outputs custom CSS on the checkout page, except the order received page."
      }
    },
    {
      "@type": "Question",
      "name": "What does PRO add for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When \"Enable cart page optimizations\" is on and the cart uses the theme's header and footer, PRO adapts the cart page. PRO also adapts the theme's container to the Split design template on screens larger than desktop."
      }
    },
    {
      "@type": "Question",
      "name": "Are there right-to-left styles for this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets, including one for the order pay page."
      }
    },
    {
      "@type": "Question",
      "name": "Can I change the space above the checkout with the \"Header\" setting?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. In version 5.1.1, the \"Header\" setting under WP Admin > Fluid Checkout > Settings > \"Integrations\" > \"Theme Impreza\" still appears but no longer changes anything on the checkout. When the checkout uses the theme's header and footer, the content gets top padding from the theme's header height."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Impreza Theme for WooCommerce

Fluid Checkout has compatibility code for the Impreza theme by UpSolution, available since Lite 1.4.0. Fluid Checkout uses Impreza's layout when the checkout shows the theme header, and adapts checkout fields and dropdowns to Impreza. Fluid Checkout PRO adapts its cart page and the Split design template to Impreza.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout with the theme header (Lite):

- When the checkout uses the theme's header and footer, Lite wraps the checkout in the theme's content containers and stops adding its own container class.
- The content gets top padding from the theme's header height.

Sticky elements (Lite): when the checkout uses the theme's header and footer, the sticky progress bar and order summary stay below the theme's header, and scrolling accounts for that header.

Distraction free checkout (Lite): when UpSolution Core is active, Lite outputs the theme's options CSS and custom CSS on the checkout page, except the order received page, depending on the theme's asset optimization and development mode. The theme options CSS is output when asset optimization is off or development mode is on. Custom CSS is output only when asset optimization is off. Lite outputs the theme options CSS only on checkout pages. There is no dedicated code that outputs it on the PRO cart page.

Fields and dropdowns (Lite):

- Lite uses borderless fields with the theme's alternate content background.
- The active item in TomSelect dropdowns uses the theme's primary gradient.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/). Related guides: [The7](https://docs.fluidcheckout.com/compatibility/themes/the7/) and [Uncode](https://docs.fluidcheckout.com/compatibility/themes/uncode/).

![Checkout with the theme's header, scrolled so the progress bar and order summary stick below the header.](./img/impreza-checkout-theme-header.webp)

![Checkout with the theme active and the distraction free header and footer.](./img/impreza-checkout-distraction-free.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky elements, theme CSS, fields and dropdowns | Yes | Same, PRO includes all Lite features |
| Cart page | No dedicated cart changes | When "Enable cart page optimizations" is on and the cart uses the theme's header and footer, uses the same theme containers and positions the sticky cart sidebar relative to the theme's header |
| Split design template | No dedicated styles | Adapts the theme's container to the Split design template on screens larger than desktop, on the checkout, cart and order pay pages |

## Cart page and Split design template in PRO

When "Enable cart page optimizations" is on and the cart uses the theme's header and footer, PRO uses the same theme containers as the checkout and positions the sticky cart sidebar relative to the theme's header.

PRO adapts the theme's container to the Split design template on screens larger than desktop, on the checkout, cart and order pay pages.

For more about the cart page, see [Optimized cart page](https://fluidcheckout.com/docs/feature-optimized-cart-page/).

![Optimized cart page with Impreza active and the theme's header and footer, with PRO; the cross-sell buttons sit close to the product names on the left.](./img/impreza-pro-cart-page.webp)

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

The compatibility code loads automatically.

The PRO cart page uses the setting "Enable cart page optimizations" in WP Admin > Fluid Checkout > Settings > "Cart". It is on by default.

The theme container and sticky element changes apply only when the checkout or cart uses the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

Before going live: On a staging site, check the checkout on desktop and mobile with both "Checkout template" options. With the distraction free checkout, check your custom CSS using the theme's asset optimization setting you plan to use. If your child theme has overrides, check those as well.

## Known issues

- Header setting: in version 5.1.1, the "Header" setting under WP Admin > Fluid Checkout > Settings > "Integrations" > "Theme Impreza" still appears but no longer changes anything on the checkout. Check the checkout on a staging site before going live.
- Theme folder: the theme folder must be named Impreza with a capital I. On a case-sensitive file system, a folder named in lowercase would not load this compatibility code. Check the folder name and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Impreza theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Impreza since Lite 1.4.0. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Impreza since PRO 2.1.6.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off.

### When does the checkout use the theme's containers?

When the checkout uses the theme's header and footer. The default "Checkout template" is "Distraction free header and footer".

### What determines the space above the checkout content?

When the checkout uses the theme's header and footer, the content gets top padding from the theme's header height.

### Does the distraction free checkout show the theme's custom CSS?

Yes, when UpSolution Core is active and the theme's asset optimization is off. Lite outputs custom CSS on the checkout page, except the order received page.

### What does PRO add for this theme?

When "Enable cart page optimizations" is on and the cart uses the theme's header and footer, PRO adapts the cart page. PRO also adapts the theme's container to the Split design template on screens larger than desktop.

### Are there right-to-left styles for this theme?

Yes. Lite has a right-to-left stylesheet for this theme. PRO has right-to-left stylesheets, including one for the order pay page.

### Can I change the space above the checkout with the "Header" setting?

No. In version 5.1.1, the "Header" setting under WP Admin > Fluid Checkout > Settings > "Integrations" > "Theme Impreza" still appears but no longer changes anything on the checkout. When the checkout uses the theme's header and footer, the content gets top padding from the theme's header height.
