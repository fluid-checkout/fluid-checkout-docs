---
title: "MailerLite for WooCommerce Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for MailerLite for WooCommerce. See how the MailerLite newsletter checkbox follows the position chosen in MailerLite."
sidebar_label: "MailerLite"
slug: /plugins/mailerlite
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for MailerLite for WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It places the MailerLite newsletter checkbox in the checkout according to the position chosen in MailerLite, and uses its own replacement for MailerLite's public script at checkout."
      }
    },
    {
      "@type": "Question",
      "name": "Is MailerLite for WooCommerce compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is included in Fluid Checkout Lite since 1.5.4. Fluid Checkout PRO includes all Lite features and adds no MailerLite code of its own."
      }
    },
    {
      "@type": "Question",
      "name": "Where does the MailerLite newsletter checkbox appear at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It follows the position selected in MailerLite. Depending on that position, it appears before the billing form, after the contact fields, in the shipping fields or before the submit area. Other positions place it after the contact fields."
      }
    },
    {
      "@type": "Question",
      "name": "When is the MailerLite newsletter checkbox not shown?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No checkbox is shown when MailerLite's checkout subscription is disabled or no subscriber group is selected. The checkbox is also not shown when MailerLite hides it. In that case, a hidden field with the value 1 is used."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the MailerLite compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when MailerLite for WooCommerce is active."
      }
    },
    {
      "@type": "Question",
      "name": "What happens if MailerLite is set to hide the checkout checkbox?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "If MailerLite hides the checkbox, the compatibility code outputs a hidden field with the value 1 instead. This applies when MailerLite's checkout subscription is enabled, the same as the other checkbox changes."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with MailerLite for WooCommerce

Fluid Checkout has compatibility code for MailerLite for WooCommerce, available since Lite 1.5.4. Fluid Checkout places the MailerLite newsletter checkbox in the checkout according to the position chosen in MailerLite. If the customer selects the checkbox in the contact, shipping or billing section, the newsletter choice appears in the summary of that completed section. Fluid Checkout PRO includes the same compatibility code and adds no MailerLite code of its own.

We recommend that you check the newsletter checkbox on a staging site before going live.

## Compatibility with MailerLite for WooCommerce

The compatibility code loads automatically when MailerLite for WooCommerce is active.

- Newsletter checkbox: when MailerLite's checkout subscription is enabled, Lite removes MailerLite's original checkbox and shows the same subscription checkbox in the position described below.
- Position: the checkbox follows the position selected in MailerLite. Depending on that position, it appears before the billing form, after the contact fields, in the shipping fields or before the submit area. Other positions place it after the contact fields.
- Label and subscriber group: the checkbox is shown only when a MailerLite subscriber group is selected. It uses MailerLite's label and preselect setting. If MailerLite hides the checkbox, a hidden field with the value 1 is used instead.
- Checkout summary: if the customer checked the box and the checkbox is placed in the contact, shipping or billing section, the newsletter label is added to that completed section.
- Checkout script: at checkout, Lite uses its own replacement for MailerLite's public script. When the customer leaves the billing email, first name or last name field, or changes the subscription checkbox, it sends the email and subscription choice to MailerLite.

The compatibility code covers the checkout. It does not add MailerLite signup forms elsewhere. The separate MailerLite signup forms plugin is a different product.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Klaviyo](https://docs.fluidcheckout.com/compatibility/plugins/klaviyo/) and [Mailchimp for WooCommerce](https://docs.fluidcheckout.com/compatibility/plugins/mailchimp/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| MailerLite newsletter checkbox at checkout | Yes, since 1.5.4 | Included from Lite |
| Position follows the MailerLite setting | Yes | Included from Lite |
| Replacement checkout script | Yes | Included from Lite |
| Additional MailerLite code in PRO | Not applicable | None |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when MailerLite for WooCommerce is active.

MailerLite's own settings control whether the checkout checkbox is enabled, its position, label, preselected state, hidden state and subscriber group.

## Known issues

- Checkbox not shown: no checkbox is shown when MailerLite's checkout subscription is disabled or no subscriber group is selected. The checkbox is also not shown when MailerLite hides it. In that case, a hidden field with the value 1 is used.
- Script issue: if MailerLite's checkout checkbox is not shown, because checkout subscription is disabled or no subscriber group is selected, a script error occurs when the customer leaves the email or name field with an email entered, and the cart email is not sent to MailerLite.
- Preselected checkbox: if the checkbox is preselected in MailerLite, a customer who unchecks it may see it checked again after leaving another field or after a checkout update. Check the newsletter checkbox on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woo-mailerlite`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for MailerLite for WooCommerce?

It places the MailerLite newsletter checkbox in the checkout according to the position chosen in MailerLite, and uses its own replacement for MailerLite's public script at checkout.

### Is MailerLite for WooCommerce compatibility included in Fluid Checkout Lite or PRO?

It is included in Fluid Checkout Lite since 1.5.4. Fluid Checkout PRO includes all Lite features and adds no MailerLite code of its own.

### Where does the MailerLite newsletter checkbox appear at checkout?

It follows the position selected in MailerLite. Depending on that position, it appears before the billing form, after the contact fields, in the shipping fields or before the submit area. Other positions place it after the contact fields.

### When is the MailerLite newsletter checkbox not shown?

No checkbox is shown when MailerLite's checkout subscription is disabled or no subscriber group is selected. The checkbox is also not shown when MailerLite hides it. In that case, a hidden field with the value 1 is used.

### Do I need to turn on the MailerLite compatibility code?

No. It loads automatically when MailerLite for WooCommerce is active.

### What happens if MailerLite is set to hide the checkout checkbox?

If MailerLite hides the checkbox, the compatibility code outputs a hidden field with the value 1 instead. This applies when MailerLite's checkout subscription is enabled, the same as the other checkbox changes.
