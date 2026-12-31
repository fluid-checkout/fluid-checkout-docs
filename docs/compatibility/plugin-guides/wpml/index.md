---
title: "WPML Compatibility with Fluid Checkout WooCommerce"
description: "Fluid Checkout is translatable with standard WordPress translation functions. See WPML String Translation, order summary styling, and Lite and PRO details."
sidebar_label: "WPML"
slug: /plugins/wpml
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with WPML and WooCommerce Multilingual?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout is translatable with the standard WordPress translation functions, and Lite 3.2.6 changed the order summary styles, which stopped the language switcher of WooCommerce Multilingual & Multicurrency from getting cut off. Fluid Checkout has no general WPML compatibility file and no code for WPML multi-currency. Multi-currency behaviour is not confirmed."
      }
    },
    {
      "@type": "Question",
      "name": "How can Fluid Checkout labels and buttons be translated with WPML String Translation?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The plugin texts go through the WordPress translation functions, so WPML String Translation can translate them by text domain. Lite uses the text domain fluid-checkout, and PRO uses fluid-checkout-pro. Check the translated labels on a staging site. See How to translate Fluid Checkout plugins."
      }
    },
    {
      "@type": "Question",
      "name": "Can checkout widget areas and trust symbols be translated per language?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The checkout widget areas are standard WordPress widget areas. Fluid Checkout has no code for per-language widgets. Whether widgets can be set per language with WPML is not confirmed."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout have compatibility code for WPML multi-currency switching?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. Fluid Checkout has no code for WPML or WooCommerce Multilingual multi-currency. How it behaves on the checkout, cart and side cart is not confirmed."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout support RTL languages?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Lite loads right to left styles when the site language is right to left. This depends on the language direction, not on WPML specifically."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with WPML and WooCommerce Multilingual

Fluid Checkout is translatable with the standard WordPress translation functions. Lite 3.2.6 changed the order summary styles, which stopped the language switcher of WooCommerce Multilingual & Multicurrency from getting cut off. Fluid Checkout has no general WPML compatibility file.

We recommend that you check translated checkout labels on a staging site before going live.

## Compatibility with WPML and WooCommerce Multilingual

- Translations: Lite and PRO use their own text domains,  `fluid-checkout`  and  `fluid-checkout-pro` , and load their translations the standard WordPress way. Lite ships translations for 83 languages. For how to translate the plugins, see  [How to translate Fluid Checkout plugins](https://fluidcheckout.com/docs/how-to-translate-fluid-checkout-plugins/) .
- WPML String Translation: the plugin texts go through the WordPress translation functions, so WPML String Translation can translate them by text domain. This is standard WordPress behaviour. Check the translated labels on a staging site.
- WPML configuration: Lite and PRO do not include a  `wpml-config.xml`  file, so WPML gets no Fluid Checkout configuration for admin texts or custom fields.
- Order summary styles: Lite 3.2.6 changed the order summary styles, which stopped elements added inside the order summary section, such as the WooCommerce Multilingual language switcher below the order summary table, from getting cut off.
- PRO language aware code: the PRO international phone field uses the active language for country names, including with WPML. The PRO Order Delivery Date compatibility passes its labels through translation functions, so they can use translations from WPML and similar plugins.
- RTL languages: Lite loads right to left styles when the site language is right to left. This depends on the language direction, not on WPML specifically.

![Checkout in a second language with translated step labels.](./img/wpml-checkout-second-language.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| General WPML compatibility file | None | None |
| Translations through WordPress translation functions | Yes, text domain `fluid-checkout` | Yes, text domain `fluid-checkout-pro` |
| `wpml-config.xml` | Not included | Not included |
| Order summary style change that stopped the language switcher getting cut off | Yes, Lite 3.2.6 | Same |
| Multi-currency code for WPML | None | None |
| RTL styles | Yes | Yes |

## Recommended settings

There are no Fluid Checkout settings specific to WPML.

![WPML String Translation screen filtered to the fluid-checkout text domain.](./img/wpml-string-translation-fluid-checkout.webp)

## Known issues

- Multi-currency: Fluid Checkout has no code for WPML or WooCommerce Multilingual multi-currency. How it behaves on the checkout, cart and side cart is not confirmed.
- Widget areas: the checkout widget areas are standard WordPress widget areas. Whether widgets can be set per language is not confirmed.

## Frequently asked questions

### Is Fluid Checkout compatible with WPML and WooCommerce Multilingual?

Fluid Checkout is translatable with the standard WordPress translation functions, and Lite 3.2.6 changed the order summary styles, which stopped the language switcher of WooCommerce Multilingual & Multicurrency from getting cut off. Fluid Checkout has no general WPML compatibility file and no code for WPML multi-currency. Multi-currency behaviour is not confirmed.

### How can Fluid Checkout labels and buttons be translated with WPML String Translation?

The plugin texts go through the WordPress translation functions, so WPML String Translation can translate them by text domain. Lite uses the text domain fluid-checkout, and PRO uses fluid-checkout-pro. Check the translated labels on a staging site. See [How to translate Fluid Checkout plugins](https://fluidcheckout.com/docs/how-to-translate-fluid-checkout-plugins/).

### Can checkout widget areas and trust symbols be translated per language?

The checkout widget areas are standard WordPress widget areas. Fluid Checkout has no code for per-language widgets. Whether widgets can be set per language with WPML is not confirmed.

### Does Fluid Checkout have compatibility code for WPML multi-currency switching?

No. Fluid Checkout has no code for WPML or WooCommerce Multilingual multi-currency. How it behaves on the checkout, cart and side cart is not confirmed.

### Does Fluid Checkout support RTL languages?

Yes. Lite loads right to left styles when the site language is right to left. This depends on the language direction, not on WPML specifically.
