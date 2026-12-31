---
title: "Klaviyo for WooCommerce Compatibility Guide"
description: "Fluid Checkout Lite has compatibility code for Klaviyo. See where the email signup checkbox and the SMS consent checkbox appear in the multi-step checkout."
sidebar_label: "Klaviyo"
slug: /plugins/klaviyo
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Klaviyo for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout Lite has compatibility code for Klaviyo. It shows the Klaviyo email signup checkbox in the Contact step. When mobile consent is enabled in Klaviyo, the SMS consent checkbox moves to the Contact step only when the billing phone field is placed in the Contact step."
      }
    },
    {
      "@type": "Question",
      "name": "Is Klaviyo compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Klaviyo code of its own, so the compatibility code works the same with PRO."
      }
    },
    {
      "@type": "Question",
      "name": "Where does the Klaviyo email opt in checkbox appear in the multi-step checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It appears in the Contact step. The compatibility code adds the Klaviyo email signup checkbox to the Contact step."
      }
    },
    {
      "@type": "Question",
      "name": "Does Klaviyo SMS marketing consent work with Fluid Checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "When mobile consent is enabled in Klaviyo, the compliance text is copied into the description of the SMS consent checkbox. The checkbox moves to the Contact step only when the billing phone field is placed in the Contact step. Otherwise, it stays in the billing fields of the Billing step. Check it on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How do I show the Klaviyo SMS consent checkbox in the Contact step?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Place the billing phone field in the Contact step. Go to WP Admin > Fluid Checkout > Settings > Phone fields, and set Billing phone > Field position to \"Contact step\". By default, the billing phone field is in the billing address, so the SMS consent checkbox is not moved to the Contact step."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Klaviyo for WooCommerce

Fluid Checkout Lite has compatibility code for Klaviyo. It shows the Klaviyo email signup checkbox in the Contact step. When mobile consent is enabled in Klaviyo, the SMS consent checkbox moves to the Contact step only when the billing phone field is placed in the Contact step. Fluid Checkout PRO adds no Klaviyo code of its own.

We recommend that you check the Klaviyo checkboxes on a staging site before going live.

## Compatibility with Klaviyo for WooCommerce

- Email signup checkbox: the compatibility code adds the Klaviyo email signup checkbox to the Contact step.
- Mobile consent: when mobile consent is enabled in Klaviyo, the code changes how the SMS consent checkbox and the compliance text are shown.
- Compliance text: the compliance text is copied into the description of the SMS consent checkbox, so it shows with the checkbox.
- SMS consent checkbox: it moves to the Contact step only when the billing phone field is placed in the Contact step. Otherwise, it stays where Klaviyo places it, in the billing fields of the Billing step.
- Default phone position: by default, the billing phone field is in the billing address, so with default settings the SMS consent checkbox is not moved to the Contact step.
- Loading: the compatibility code loads only when Klaviyo is active.

Klaviyo is listed on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Contact step with the Klaviyo email signup checkbox.](./img/klaviyo-email-signup-contact-step.webp)

## Email newsletter signup checkbox in the Contact step

The Klaviyo email signup checkbox is added to the Contact step. It shows across the full width of the form.

## SMS marketing consent and mobile compliance text placement

This applies when mobile consent is enabled in Klaviyo. The position of the SMS consent checkbox depends on where the billing phone field is placed:

- Billing phone in the Contact step: the SMS consent checkbox moves to the Contact step.
- Billing phone in the billing address, the default: the SMS consent checkbox stays in the billing fields of the Billing step.

In both cases, the compliance text shows as the description of the SMS consent checkbox.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Email signup checkbox added to the Contact step | Yes | Same, from Lite code |
| Compliance text copied into the SMS consent checkbox description | Yes | Same, from Lite code |
| SMS consent checkbox moved to the Contact step, when the billing phone field is in the Contact step | Yes | Same, from Lite code |
| Klaviyo compatibility file in PRO | Not applicable | None |

## Recommended settings

No Fluid Checkout setting is required for Klaviyo.

To show the SMS consent checkbox in the Contact step, place the billing phone field in the Contact step:

1. Go to WP Admin > Fluid Checkout > Settings > Phone fields.
2. Set Billing phone > Field position to "Contact step".
3. Save the settings.

## Known issues

- SMS consent checkbox: check where it appears with your billing phone position on a staging site before going live.
- Started Checkout events: check the Klaviyo Started Checkout events on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Klaviyo for WooCommerce?

Fluid Checkout Lite has compatibility code for Klaviyo. It shows the Klaviyo email signup checkbox in the Contact step. When mobile consent is enabled in Klaviyo, the SMS consent checkbox moves to the Contact step only when the billing phone field is placed in the Contact step.

### Is Klaviyo compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite. Fluid Checkout PRO has no Klaviyo code of its own, so the compatibility code works the same with PRO.

### Where does the Klaviyo email opt in checkbox appear in the multi-step checkout?

It appears in the Contact step. The compatibility code adds the Klaviyo email signup checkbox to the Contact step.

### Does Klaviyo SMS marketing consent work with Fluid Checkout?

When mobile consent is enabled in Klaviyo, the compliance text is copied into the description of the SMS consent checkbox. The checkbox moves to the Contact step only when the billing phone field is placed in the Contact step. Otherwise, it stays in the billing fields of the Billing step. Check it on a staging site before going live.

### How do I show the Klaviyo SMS consent checkbox in the Contact step?

Place the billing phone field in the Contact step. Go to WP Admin > Fluid Checkout > Settings > Phone fields, and set Billing phone > Field position to "Contact step". By default, the billing phone field is in the billing address, so the SMS consent checkbox is not moved to the Contact step.
