---
title: "WooCommerce Social Login Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for WooCommerce Social Login by SkyVerge. See where the social login buttons appear at checkout."
sidebar_label: "WooCommerce Social Login"
slug: /plugins/social-login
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
        "name": "What does the compatibility code do for WooCommerce Social Login?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "It shows and centers the WooCommerce Social Login buttons below the login prompt with the contact fields at checkout. These buttons are shown to visitors who are not logged in."
        }
      },
      {
        "@type": "Question",
        "name": "Is WooCommerce Social Login compatibility included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Fluid Checkout Lite includes the compatibility code since 4.1.4. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WooCommerce Social Login."
        }
      },
      {
        "@type": "Question",
        "name": "How do I show the social login buttons at checkout?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Select \"Checkout\" in \"Display Social Login buttons on:\", under WP Admin > WooCommerce > Settings > Social Login > Settings. WooCommerce Social Login must also output at least one button."
        }
      },
      {
        "@type": "Question",
        "name": "Does the compatibility code remove the original social login buttons?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It adds its own buttons and keeps the plugin's original buttons."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code work with Nextend Social Login?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It is for WooCommerce Social Login by SkyVerge. Nextend Social Login is a different plugin."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on the WooCommerce Social Login compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. It loads automatically when WooCommerce Social Login is active."
        }
      },
      {
        "@type": "Question",
        "name": "Can a developer turn off the WooCommerce Social Login compatibility code?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Developers can use the filter fc_enable_compat_plugin_woocommerce-social-login for the compatibility code and fc_enable_compat_plugin_style_woocommerce-social-login for its stylesheet. Both are enabled by default."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with WooCommerce Social Login

Fluid Checkout has compatibility code for WooCommerce Social Login by SkyVerge, available since Lite 4.1.4. Fluid Checkout displays the social login buttons below the login prompt at checkout for visitors who are not logged in. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WooCommerce Social Login.

We recommend that you check the checkout as a logged-out visitor on a staging site before going live. Use the same social login display options as the live site, and complete a social login to check that the customer returns to checkout.

## Compatibility with WooCommerce Social Login

The compatibility code loads automatically when WooCommerce Social Login is active.

- Social login buttons: for visitors who are not logged in to WordPress, Lite shows the WooCommerce Social Login buttons below the login prompt with the contact fields at checkout. These buttons return to the checkout page.
- Styling: Lite centers the social login buttons.
- Original buttons: the compatibility code adds its own buttons and does not remove the plugin's original buttons. WooCommerce Social Login also adds buttons at the end of the WooCommerce login form and can add a separate notice on the checkout page.

This page covers WooCommerce Social Login by SkyVerge. Nextend Social Login is a separate plugin with its own guide: [Nextend Social Login compatibility](https://docs.fluidcheckout.com/compatibility/plugins/nextend-social-login/).

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

![WooCommerce Social Login settings for choosing where to display the social login buttons.](./img/woocommerce-social-login-settings.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Compatibility code for WooCommerce Social Login | Yes, since 4.1.4 | Included from Lite; no dedicated code |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when WooCommerce Social Login is active.

WooCommerce Social Login has the setting "Display Social Login buttons on:" in WP Admin > WooCommerce > Settings > Social Login > Settings. Its options are:

- Checkout
- My Account
- Checkout Notice

"Checkout" and "My Account" are selected by default. The compatibility code adds the buttons only when "Checkout" is selected and WooCommerce Social Login outputs at least one button.

## Known issues

- Buttons not shown: the buttons below the login prompt are not added if "Checkout" is not selected in "Display Social Login buttons on:", or if WooCommerce Social Login outputs no buttons. Selecting only "Checkout Notice" does not add these buttons. Check the login buttons on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woocommerce-social-login`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for WooCommerce Social Login?

It shows and centers the WooCommerce Social Login buttons below the login prompt with the contact fields at checkout. These buttons are shown to visitors who are not logged in.

### Is WooCommerce Social Login compatibility included in Fluid Checkout Lite or PRO?

Fluid Checkout Lite includes the compatibility code since 4.1.4. Fluid Checkout PRO includes the Lite compatibility code but has no dedicated code for WooCommerce Social Login.

### How do I show the social login buttons at checkout?

Select "Checkout" in "Display Social Login buttons on:", under WP Admin > WooCommerce > Settings > Social Login > Settings. WooCommerce Social Login must also output at least one button.

### Does the compatibility code remove the original social login buttons?

No. It adds its own buttons and keeps the plugin's original buttons.

### Does this compatibility code work with Nextend Social Login?

No. It is for WooCommerce Social Login by SkyVerge. Nextend Social Login is a different plugin.

### Do I need to turn on the WooCommerce Social Login compatibility code?

No. It loads automatically when WooCommerce Social Login is active.

### Can a developer turn off the WooCommerce Social Login compatibility code?

Yes. Developers can use the filter fc_enable_compat_plugin_woocommerce-social-login for the compatibility code and fc_enable_compat_plugin_style_woocommerce-social-login for its stylesheet. Both are enabled by default.
