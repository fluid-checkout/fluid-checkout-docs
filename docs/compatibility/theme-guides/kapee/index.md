---
title: "Kapee Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Kapee. See how Lite adapts checkout fields and sticky headers, and what PRO adds for the cart and order details."
sidebar_label: "Kapee"
slug: /themes/kapee
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is compatibility with the Kapee theme included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Kapee since Lite 3.2.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Kapee since PRO 2.2.3."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on compatibility with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The optional \"Checkout progress\" setting controls only the theme's progress section."
      }
    },
    {
      "@type": "Question",
      "name": "How do I show the theme's progress section in the checkout header?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Go to WP Admin > Fluid Checkout > Settings, open \"Integrations\", and turn on \"Checkout progress\" under \"Theme Kapee\". It is off by default. The progress section shows in the checkout header when the checkout uses the distraction free header and footer."
      }
    },
    {
      "@type": "Question",
      "name": "Does the theme's progress section show on the cart and order received pages?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The description of the \"Checkout progress\" setting mentions the cart and order received pages, but the theme's progress section shows only at checkout."
      }
    },
    {
      "@type": "Question",
      "name": "Are there dedicated styles for the side cart or the order pay page with this theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. There is no dedicated side cart or order pay compatibility for this theme. The PRO side cart is off by default."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Kapee Theme for WooCommerce

Fluid Checkout has compatibility code for the Kapee theme, available since Lite 3.2.5. Fluid Checkout adapts the checkout fields to Kapee and follows its desktop, tablet and mobile sticky header settings. You can optionally show Kapee's own progress section in the distraction free checkout header. Fluid Checkout PRO adds matching changes for the cart page and styles for order details. This page describes the released behaviour of version 5.1.1.

We recommend that you check the checkout and cart on a staging site before going live.

## Compatibility with this theme

The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns this compatibility on or off.

Checkout layout (Lite):

- Lite stops adding its own container class.
- When the checkout uses the theme's header and footer, Lite adds a full width column class.

Sticky header (Lite): when the checkout uses the theme's header and footer, Lite positions the sticky progress bar and sidebar relative to the theme's sticky header. It follows the theme's separate sticky header settings for desktop, tablet and mobile.

Form fields and place order button (Lite):

- Lite sets the checkout field height and left padding.
- Lite uses the theme's border color, border width, corners and font size for fields.
- Lite sets the place order button color.

Optional progress section (Lite): when "Checkout progress" is on and the checkout uses the distraction free header and footer, Lite shows the theme's progress section in the checkout header, without the theme's page title. This requires a theme version that provides that section.

Checkout styles (Lite): the styles remove the bottom margin of the billing address fields, apply the theme's input background to checkboxes, and adjust the Select2 arrow.

For other compatible themes, see [Theme compatibility](https://docs.fluidcheckout.com/compatibility/themes/).

![Checkout with the theme active and the theme's header and footer.](./img/kapee-checkout-theme-header.webp)

![Checkout with the theme's optional progress section in the distraction free header.](./img/kapee-checkout-progress-section.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Checkout layout, sticky header, fields and styles | Yes | Same, PRO includes all Lite features |
| Optional progress section | Shown in the distraction free checkout header when "Checkout progress" is on | Same at checkout. On the distraction free cart page, removes the theme's page title from that section |
| Cart page | No dedicated cart changes | Uses the same full width column class when the cart page feature is on and the cart uses the theme's header and footer. Removes the original cross sell output, and adjusts cart margins and width, cross sell prices and the proceed to checkout button |
| Order details | No dedicated order styles | Adjusts the order overview and bank transfer details |
| Side cart | No dedicated side cart code | The PRO side cart is off by default. No dedicated side cart compatibility |

## Cart page and order details in PRO

When "Enable cart page optimizations" is on and the cart uses the theme's header and footer, PRO adds the same full width column class as the checkout. PRO uses the same sticky header settings for the cart sidebar.

On the cart page, PRO removes WooCommerce's original cross sell output, because PRO displays cross sells itself. PRO adjusts cart margins and width, cross sell prices and the proceed to checkout button. PRO reuses the Lite Select2 styles on the cart page.

On the distraction free cart page, PRO removes the theme's page title from the theme's progress section. The theme's progress section itself shows only at checkout.

On order details, PRO adjusts the order overview and bank transfer details.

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

The compatibility code loads automatically. One optional setting is specific to this theme:

| Settings section | Setting | Default |
|---|---|---|
| "Integrations" > "Theme Kapee" | "Checkout progress" | Off |

Find it in WP Admin > Fluid Checkout > Settings > Integrations.

![Integrations settings showing the theme's checkout progress setting.](./img/kapee-integrations-settings.webp)

The PRO cart page uses the setting "Enable cart page optimizations" in WP Admin > Fluid Checkout > Settings > "Cart". It is on by default.

The theme container and sticky header changes apply only when the checkout or cart uses the theme's header and footer. For the checkout, set "Checkout template" to "Theme's header and footer", as described under Checkout header and footer above. This setting changes the checkout only.

## Known issues

- Checkout progress: the description of the "Checkout progress" setting mentions the cart and order received pages, but the theme's progress section shows only at checkout. Check the checkout, cart and order received pages on a staging site before going live.
- Place order button: in version 5.1.1, the place order button does not use the checkout button colors chosen in the theme. Check the place order button on a staging site before going live.
- Side cart: the PRO side cart is off by default. There is no dedicated side cart compatibility for this theme. If you turn it on, check it on a staging site before going live.
- On desktop screens, the PRO cart page may appear compressed on the right side, with prices and buttons extending outside or overlapping their panels. Check the cart page on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with the Kapee theme included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Kapee since Lite 3.2.5. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Kapee since PRO 2.2.3.

### Do I need to turn on compatibility with this theme?

No. The compatibility code loads automatically when this theme, or a child theme of it, is active. There is no admin setting that turns it on or off. The optional "Checkout progress" setting controls only the theme's progress section.

### How do I show the theme's progress section in the checkout header?

Go to WP Admin > Fluid Checkout > Settings, open "Integrations", and turn on "Checkout progress" under "Theme Kapee". It is off by default. The progress section shows in the checkout header when the checkout uses the distraction free header and footer.

### Does the theme's progress section show on the cart and order received pages?

No. The description of the "Checkout progress" setting mentions the cart and order received pages, but the theme's progress section shows only at checkout.

### Are there dedicated styles for the side cart or the order pay page with this theme?

No. There is no dedicated side cart or order pay compatibility for this theme. The PRO side cart is off by default.
