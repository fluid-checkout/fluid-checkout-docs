---
title: "Flexible Checkout Fields Compatibility Guide"
description: "Fluid Checkout has compatibility code for Flexible Checkout Fields, free and PRO. See custom checkbox fields in the step review text and conditional logic."
sidebar_label: "Flexible Checkout Fields"
slug: /plugins/flexible-checkout-fields
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Flexible Checkout Fields?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Flexible Checkout Fields by WP Desk. For the free edition, it shows a checked custom checkbox field in the step review text together with its field label. With default settings, that text reads \"Label: 1\"."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout work with Flexible Checkout Fields PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Flexible Checkout Fields PRO. It adds the conditional logic results field of Flexible Checkout Fields PRO once, before the checkout form, and applies the conditional logic results before the checkout fields are validated. If you use the pricing fields of Flexible Checkout Fields PRO, check them on a staging site before going live."
      }
    },
    {
      "@type": "Question",
      "name": "How are custom checkbox fields shown in the step review sections?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "A checked custom checkbox field is shown in the step review text together with its field label, as the label, a colon and the stored value. The compatibility code does not turn the value into \"yes\". With default settings, the stored value is 1, so the text reads \"Label: 1\"."
      }
    },
    {
      "@type": "Question",
      "name": "Is the Flexible Checkout Fields compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in Fluid Checkout Lite, for both the free edition and Flexible Checkout Fields PRO. It works the same with Fluid Checkout PRO, which has no Flexible Checkout Fields code of its own."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Flexible Checkout Fields for WooCommerce

Fluid Checkout has compatibility code for Flexible Checkout Fields by WP Desk, both the free edition and Flexible Checkout Fields PRO. For the free edition, the code shows a checked custom checkbox field in the step review text together with its field label. For Flexible Checkout Fields PRO, it applies the conditional logic results when the checkout fields are validated. The compatibility code is part of Fluid Checkout Lite and works the same with Fluid Checkout PRO.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with Flexible Checkout Fields for WooCommerce

- Free edition: the compatibility code formats the step review text of a checked custom checkbox field as the field label, a colon and the stored value.
- Flexible Checkout Fields PRO: the compatibility code adds the hidden conditional logic results field once, before the checkout form, so it is not added several times.
- Flexible Checkout Fields PRO: before the checkout fields are validated, the code applies the conditional logic results. It sets whether a field is required, and it leaves out fields that the logic hides from validation.
- Loading: each compatibility file loads only when the matching plugin is active.

Flexible Checkout Fields (free and Pro) is listed under checkout fields on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Checkout with custom Flexible Checkout Fields in the checkout steps.](./img/flexible-checkout-fields-checkout-custom-fields.webp)

## Custom checkbox fields in the step review text

Flexible Checkout Fields uses its own checkbox field type. The compatibility code adds the field label to the step review text of that field, but it does not turn the stored value into "yes". The stored checkbox value of the free edition is 1 by default, or the placeholder if one is set.

So with default settings, the review text of a checked custom checkbox reads "Label: 1".

Other custom field types, such as date picker, file, multi checkbox, color, image or radio variants, have no dedicated code. They use the generic review text handling. Check each custom field type on a staging site before going live.

For how the step review sections work, see [Saved checkout data and step review sections](https://fluidcheckout.com/docs/feature-saved-checkout-data/).

![Step review section showing the saved values of custom fields, including a custom checkbox field.](./img/flexible-checkout-fields-step-review-checkbox.webp)

## Conditional logic with Flexible Checkout Fields PRO

Flexible Checkout Fields PRO adds conditional logic, which can show, hide or make fields required depending on other fields. The compatibility code adapts this logic for the checkout:

- Results field: the hidden field that holds the conditional logic results is added once, before the checkout form.
- Validation: before validation, the code reads the posted results and applies them to the checkout, billing and shipping fields.
- Required and hidden fields: a result of required sets the field as required. A field that the logic hides, or does not show, is left out of validation.

For the field validation of the plugin itself, see [Instant field validation](https://fluidcheckout.com/docs/feature-instant-field-validation/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Free edition: custom checkbox in the step review text | Shows the field label with the stored value | Same, from Lite code |
| Flexible Checkout Fields PRO: conditional logic results field and validation | Yes | Same, from Lite code |
| Flexible Checkout Fields compatibility file in PRO | Not applicable | None. PRO uses the Lite code |
| Setting specific to Flexible Checkout Fields | None | None |

## Recommended settings

There are no Fluid Checkout settings specific to Flexible Checkout Fields.

For the general options to change checkout fields, see [Customize checkout fields](https://fluidcheckout.com/docs/customize-checkout-fields/).

## Known issues

- Pricing fields: Fluid Checkout has no code for the pricing fields of Flexible Checkout Fields PRO. If you use pricing fields, check them on a staging site before going live.
- Other custom field types: check custom field types such as date picker, file and multi checkbox in the steps and in the review text on a staging site before going live.
- Checkout Block: check these fields with the Checkout Block on a staging site before going live.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Flexible Checkout Fields?

Fluid Checkout has compatibility code for Flexible Checkout Fields by WP Desk. For the free edition, it shows a checked custom checkbox field in the step review text together with its field label. With default settings, that text reads "Label: 1".

### Does Fluid Checkout work with Flexible Checkout Fields PRO?

Fluid Checkout has compatibility code for Flexible Checkout Fields PRO. It adds the conditional logic results field of Flexible Checkout Fields PRO once, before the checkout form, and applies the conditional logic results before the checkout fields are validated. If you use the pricing fields of Flexible Checkout Fields PRO, check them on a staging site before going live.

### How are custom checkbox fields shown in the step review sections?

A checked custom checkbox field is shown in the step review text together with its field label, as the label, a colon and the stored value. The compatibility code does not turn the value into "yes". With default settings, the stored value is 1, so the text reads "Label: 1".

### Is the Flexible Checkout Fields compatibility code in Lite or PRO?

It is in Fluid Checkout Lite, for both the free edition and Flexible Checkout Fields PRO. It works the same with Fluid Checkout PRO, which has no Flexible Checkout Fields code of its own.
