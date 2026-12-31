---
title: "Wordfence Security Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Wordfence Security. See how the checkout login, the Wordfence login script and the login messages are handled."
sidebar_label: "Wordfence Security"
slug: /plugins/wordfence
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is the checkout compatible with Wordfence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Lite includes compatibility code for Wordfence. It turns off the built-in AJAX login when Wordfence is active, so Wordfence can handle the login. At checkout, it uses an adapted copy of the Wordfence login script."
      }
    },
    {
      "@type": "Question",
      "name": "Is Wordfence compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite since 4.0.4, for Wordfence Security. Fluid Checkout PRO includes all Lite features and adds no Wordfence code of its own."
      }
    },
    {
      "@type": "Question",
      "name": "Where do login error messages appear with Wordfence?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The adapted login script puts WooCommerce login messages directly before the login form."
      }
    },
    {
      "@type": "Question",
      "name": "Does the compatibility code configure the Wordfence firewall?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. The compatibility code covers checkout login only. It does not configure Wordfence and does not cover its firewall, malware scanning or caching."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Wordfence compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Wordfence is active."
      }
    },
    {
      "@type": "Question",
      "name": "Does Wordfence have its own setting for WooCommerce login?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Wordfence has its own setting under \"WooCommerce & Custom Integrations\" > \"WooCommerce integration\". It is off by default in Wordfence 9.0.2. Lite does not change this setting."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Wordfence Security

Fluid Checkout has compatibility code for Wordfence Security, available since Lite 4.0.4. When Wordfence Security is active, Fluid Checkout turns off its own AJAX login and uses an adapted copy of the Wordfence login script at checkout. Fluid Checkout PRO includes the same compatibility code and adds no Wordfence code of its own.

We recommend that you check the checkout login on a staging site before going live.

## Compatibility with Wordfence

- AJAX login: Lite turns off its own AJAX login whenever Wordfence is active, so Wordfence can handle the login.
- Login script: at checkout, Lite registers an adapted copy of the Wordfence login script in place of the original. Wordfence decides whether to load that script.
- Login messages: the adapted script puts WooCommerce login messages directly before the login form. This is meant for the login popup.
- Loading: the compatibility code loads automatically when Wordfence is active.

For other compatible plugins, see the [plugin compatibility list](https://docs.fluidcheckout.com/compatibility/plugins/).

![Checkout showing "Already have an account?" and the "Log in" link.](./img/wordfence-checkout-login-link.webp)

## Login popup and login messages

Returning customers can choose the "Log in" link next to "Already have an account?". The login popup has the title "Log in to your account".

Wordfence loads its login script when reCAPTCHA is enabled or when any user has two-factor authentication or a passkey active. The adapted script keeps Wordfence's login code for:

- Login messages
- reCAPTCHA
- Two-factor authentication
- Passkeys

![The "Log in to your account" popup at checkout.](./img/wordfence-login-popup.webp)

![The login popup with a login error message directly before the login form.](./img/wordfence-login-popup-error.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| AJAX login turned off when Wordfence is active | Yes, since 4.0.4 | Included from Lite |
| Adapted Wordfence login script at checkout | Yes | Included from Lite |
| Additional Wordfence code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off.

To show the login link for returning customers:

1. Go to WP Admin > Fluid Checkout > Settings.
2. Go to "Customer accounts".
3. Under "Login at checkout", enable "Enable log-in during checkout".
4. Save the changes.

Wordfence has its own setting under "WooCommerce & Custom Integrations" > "WooCommerce integration". It is off by default in Wordfence 9.0.2. Lite does not change this setting.

## Known issues

- AJAX login: Lite turns off its own AJAX login whenever Wordfence is active, even if the Wordfence two-factor authentication, reCAPTCHA or WooCommerce integration is not enabled.
- Other pages: the adapted login script is registered only on the checkout page. On other pages, such as My Account, the compatibility code leaves Wordfence's own script unchanged.
- Firewall and scanning: the compatibility code covers checkout login only, not the Wordfence firewall, malware scanning or caching.
- Wordfence Login Security: this is a separate plugin. It has its own compatibility code, which uses the same adapted login script.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name,  `wordfence` .

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is the checkout compatible with Wordfence?

Lite includes compatibility code for Wordfence. It turns off the built-in AJAX login when Wordfence is active, so Wordfence can handle the login. At checkout, it uses an adapted copy of the Wordfence login script.

### Is Wordfence compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite since 4.0.4, for Wordfence Security. Fluid Checkout PRO includes all Lite features and adds no Wordfence code of its own.

### Where do login error messages appear with Wordfence?

The adapted login script puts WooCommerce login messages directly before the login form.

### Does the compatibility code configure the Wordfence firewall?

No. The compatibility code covers checkout login only. It does not configure Wordfence and does not cover its firewall, malware scanning or caching.

### Do I need to turn on the Wordfence compatibility code?

No. It loads automatically when Wordfence is active.

### Does Wordfence have its own setting for WooCommerce login?

Yes. Wordfence has its own setting under "WooCommerce & Custom Integrations" > "WooCommerce integration". It is off by default in Wordfence 9.0.2. Lite does not change this setting.
