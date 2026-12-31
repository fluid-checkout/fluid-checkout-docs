---
title: "Porto Theme Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for the Porto theme. See the Porto checkout steps section, checkout type 2, sticky header offsets, and button colors."
sidebar_label: "Porto"
slug: /themes/porto
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with the Porto theme?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for the Porto theme, in Lite and PRO. It adjusts the checkout layout, the sticky offsets of the progress bar and sidebar, the button colors and the field styles. With the \"Checkout progress\" setting on, it can also show the Porto checkout steps section above the checkout. \"Checkout progress\" is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "How do I show the Porto checkout steps section with Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Turn on \"Checkout progress\" in the Integrations settings, in the \"Theme Porto\" group, under WP Admin > Fluid Checkout > Settings. It is off by default. The section then shows above the checkout content, only with the distraction free header and footer. With PRO and the PRO cart page enabled, it also shows above the cart content, with the distraction free cart header and footer."
      }
    },
    {
      "@type": "Question",
      "name": "Does the Porto checkout steps section show on the order received page?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The \"Checkout progress\" setting does not add the Porto checkout steps section to the order received page. It adds the section only on the checkout page, and on the cart page with PRO and the PRO cart page enabled. With the theme's header and footer, Porto can show its steps through its own header area."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Porto checkout type 2?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Porto checkout type 2. Lite removes a Porto element that is added only with Porto checkout type 2, which fixes a layout issue with that checkout type."
      }
    },
    {
      "@type": "Question",
      "name": "Is the Porto compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in both. Fluid Checkout Lite includes the code for the checkout layout, sticky offsets, button colors, field styles and the Porto checkout steps section on the checkout. Fluid Checkout PRO adds the code for the PRO cart page, including the steps section above the cart."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Porto Theme for WooCommerce

Fluid Checkout has compatibility code for the Porto theme, in Lite and PRO. The code adjusts the checkout layout, the sticky offsets of the progress bar and sidebar, the button colors and the field styles. With the "Checkout progress" setting on, it can show the Porto checkout steps section above the checkout, when the distraction free header and footer are used.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with Porto Theme for WooCommerce

- Layout: with the theme's header and footer, the checkout content is placed inside the Porto page layout.
- Checkout type 2: Lite removes a Porto element that is added only with Porto checkout type 2. The changelog lists this as a fix for a layout issue with checkout type 2.
- Sticky header: with the theme's header and footer, when the Porto sticky header is on for the page, the progress bar and the sidebar stick below the Porto sticky header.
- Button colors: the primary button colors come from the Porto colors.
- Field styles: compatibility styles adjust the field height, padding, accent color, border and font size.
- Child themes: the theme compatibility code also loads for a child theme of Porto, if the parent theme folder keeps its slug.

Porto is listed on the [themes compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/themes/) list.

![Desktop checkout with the Porto theme.](./img/porto-checkout-desktop.webp)

## Porto checkout progress: showing the theme checkout steps section

The "Checkout progress" setting is in the Integrations settings, in the "Theme Porto" group, under WP Admin > Fluid Checkout > Settings. It is off by default.

When it is on, the Porto checkout steps section shows:

- On the checkout page, above the checkout content, only with the distraction free header and footer.
- On the cart page, above the cart content, with PRO and the PRO cart page enabled, only with the distraction free cart header and footer.

The setting does not add the section to the order received page. With the theme's header and footer, the plugin does not add the section.

To show the section:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Open the Integrations settings.
3. In the "Theme Porto" group, turn on "Checkout progress".
4. Save the settings.

![Porto checkout steps section above the checkout, with the distraction free header.](./img/porto-checkout-steps-section.webp)

## Sticky order summary and progress bar below the Porto header

With the theme's header and footer, when the Porto sticky header is on for the page, the progress bar and the sidebar stick relative to the Porto sticky header. This applies on desktop, and on tablet and mobile unless Porto disables its sticky header there.

With PRO, the same applies to the cart sidebar.

## Button colors and field styles on Porto

- Button colors: the primary buttons use the Porto heading color, a lighter shade of it on hover, and the Porto body background color for the button text.
- PRO address book: the add and save buttons of the PRO address book get Porto button classes.
- Fields: compatibility styles set the field height, padding, accent color, border and font size.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Porto page layout around the content, with the theme's header and footer | Yes, checkout | Same, plus the PRO cart page |
| Checkout type 2 layout fix | Yes | Same, from Lite code |
| Sticky offsets below the Porto sticky header | Progress bar and sidebar | Same, plus the cart sidebar |
| Button colors and field styles | Yes | Same, plus Porto classes on the address book buttons |
| Porto checkout steps section with "Checkout progress" | Checkout page, with the distraction free header and footer | Same, plus the cart page when the PRO cart page is enabled, with the distraction free cart header and footer |

## Recommended settings

- "Checkout progress" is off by default. Turn it on to show the Porto checkout steps section above the checkout, with the distraction free header and footer.
- With PRO and the PRO cart page enabled, the same setting also shows the section above the cart, with the distraction free cart header and footer.

![Fluid Checkout Integrations settings with the Theme Porto group and the Checkout progress option.](./img/porto-integrations-checkout-progress-setting.webp)

## Known issues

- Setting description: the description of "Checkout progress" in the settings names the checkout, cart and order received pages. The code shows the section only on the checkout page, and on the cart page with PRO, and only with the distraction free header and footer.
- Order received page: with the theme's header and footer, Porto can show its steps through its own header area. Check the order received page on a staging site before going live.
- Other Porto checkout types: only type 2 has a specific fix. If you use another Porto checkout type, check the checkout on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with the Porto theme?

Fluid Checkout has compatibility code for the Porto theme, in Lite and PRO. It adjusts the checkout layout, the sticky offsets of the progress bar and sidebar, the button colors and the field styles. With the "Checkout progress" setting on, it can also show the Porto checkout steps section above the checkout. "Checkout progress" is off by default.

### How do I show the Porto checkout steps section with Fluid Checkout?

Turn on "Checkout progress" in the Integrations settings, in the "Theme Porto" group, under WP Admin > Fluid Checkout > Settings. It is off by default. The section then shows above the checkout content, only with the distraction free header and footer. With PRO and the PRO cart page enabled, it also shows above the cart content, with the distraction free cart header and footer.

### Does the Porto checkout steps section show on the order received page?

No. The "Checkout progress" setting does not add the Porto checkout steps section to the order received page. It adds the section only on the checkout page, and on the cart page with PRO and the PRO cart page enabled. With the theme's header and footer, Porto can show its steps through its own header area.

### Does Fluid Checkout work with Porto checkout type 2?

Fluid Checkout has compatibility code for Porto checkout type 2. Lite removes a Porto element that is added only with Porto checkout type 2, which fixes a layout issue with that checkout type.

### Is the Porto compatibility code in Lite or PRO?

It is in both. Fluid Checkout Lite includes the code for the checkout layout, sticky offsets, button colors, field styles and the Porto checkout steps section on the checkout. Fluid Checkout PRO adds the code for the PRO cart page, including the steps section above the cart.
