---
title: "MailPoet Compatibility with Fluid Checkout for WooCommerce"
description: "Fluid Checkout has compatibility code for MailPoet. See where the MailPoet newsletter opt in checkbox appears in the multi-step checkout, plus Lite and PRO."
sidebar_label: "MailPoet"
slug: /plugins/mailpoet
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with MailPoet?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for MailPoet. When MailPoet is set to show the opt in checkbox before the terms and conditions, the code shows it after the Contact step fields. The compatibility code is part of Fluid Checkout Lite."
      }
    },
    {
      "@type": "Question",
      "name": "Where does the MailPoet opt in checkbox appear with Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It depends on the MailPoet position setting. When MailPoet is set to show the opt in checkbox before the terms and conditions, it appears after the Contact step fields. With the MailPoet default position, after the billing info, it stays in the Billing step."
      }
    },
    {
      "@type": "Question",
      "name": "Is the MailPoet compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in Fluid Checkout Lite. Fluid Checkout PRO has no MailPoet code of its own, so the compatibility code works the same with PRO."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with MailPoet for WooCommerce

Fluid Checkout has compatibility code for MailPoet. When MailPoet is set to show the opt in checkbox before the terms and conditions, the code shows it after the Contact step fields. With the MailPoet default position, after the billing info, the checkbox stays in the Billing step. The compatibility code is part of Fluid Checkout Lite.

We recommend that you check the opt in checkbox on a staging site before going live.

## Compatibility with MailPoet for WooCommerce

- Position: the compatibility code moves the MailPoet opt in checkbox only when MailPoet places it before the terms and conditions. It then shows the checkbox after the Contact step fields.
- Default position: MailPoet places the checkbox after the billing info by default. In that case, the checkbox stays in the Billing step.
- Other positions: the other MailPoet positions are not moved either.
- Loading: the compatibility code loads only when MailPoet is active.

MailPoet is listed under analytics and marketing on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Checkout with the MailPoet opt in checkbox after the Contact step fields, when MailPoet places it before the terms and conditions.](./img/mailpoet-opt-in-contact-step.webp)

## Where the MailPoet opt in checkbox appears in the multi-step checkout

The position depends on the MailPoet setting for the checkout opt in position:

- Before terms and conditions: the checkbox shows after the Contact step fields.
- After billing info, the MailPoet default: the checkbox stays in the Billing step.
- Other MailPoet positions: the checkbox is not moved.

![MailPoet WooCommerce opt in setting.](./img/mailpoet-woocommerce-opt-in-setting.webp)

## Saving the opt in choice across checkout steps

MailPoet reads the opt in choice when the order is processed. Fluid Checkout has no code that saves or restores the MailPoet checkbox.

Check the opt in across the checkout steps on a staging site before going live.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Opt in checkbox moved after the Contact step fields, when MailPoet places it before the terms and conditions | Yes | Same, from Lite code |
| MailPoet compatibility file in PRO | Not applicable | None |
| Code that saves or restores the MailPoet checkbox | None | None |

## Recommended settings

To show the opt in checkbox after the Contact step fields, set the MailPoet checkout opt in position so that the checkbox shows before the terms and conditions. There is no Fluid Checkout setting specific to MailPoet.

## Known issues

- Opt in state: check the opt in across the checkout steps on a staging site before going live.
- Checkout Block: check MailPoet with the Checkout Block on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with MailPoet?

Fluid Checkout has compatibility code for MailPoet. When MailPoet is set to show the opt in checkbox before the terms and conditions, the code shows it after the Contact step fields. The compatibility code is part of Fluid Checkout Lite.

### Where does the MailPoet opt in checkbox appear with Fluid Checkout?

It depends on the MailPoet position setting. When MailPoet is set to show the opt in checkbox before the terms and conditions, it appears after the Contact step fields. With the MailPoet default position, after the billing info, it stays in the Billing step.

### Is the MailPoet compatibility code in Lite or PRO?

It is in Fluid Checkout Lite. Fluid Checkout PRO has no MailPoet code of its own, so the compatibility code works the same with PRO.
