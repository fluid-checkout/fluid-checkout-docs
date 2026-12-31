---
title: "Packlink PRO Shipping Compatibility with Fluid Checkout"
description: "Fluid Checkout has compatibility code for Packlink PRO Shipping. See how customers select a Packlink pickup point and view carrier logos at checkout."
sidebar_label: "Packlink PRO Shipping"
slug: /plugins/packlink-pro-shipping
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "What does the compatibility code do for Packlink PRO Shipping?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It lets customers choose a Packlink pickup point at checkout and requires a selection before they continue. It also shows the selected pickup point address in the summary of the completed shipping section, and it can show carrier logos with Packlink shipping methods."
      }
    },
    {
      "@type": "Question",
      "name": "Is Packlink PRO Shipping compatibility included in Fluid Checkout Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Both. Fluid Checkout Lite has had compatibility code for Packlink PRO Shipping since 3.2.3. It includes the pickup point selection and carrier logos. Fluid Checkout PRO includes all Lite features. Since PRO 2.2.2, it adds its own compatibility code, which uses Packlink pickup points with Local pickup. PRO also adds the shipping country and postcode fields for selecting the pickup shipping zone."
      }
    },
    {
      "@type": "Question",
      "name": "Can a customer continue without selecting a Packlink pickup point?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. If the customer selects a Packlink pickup method, the customer must also select a pickup point. Otherwise, the customer sees \"Selecting a pickup point is required before proceeding.\""
      }
    },
    {
      "@type": "Question",
      "name": "When do Packlink carrier logos appear at checkout?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The carrier logo appears with the shipping method when the Packlink method is set to display its logo. If no logo is available, Packlink's box image is used."
      }
    },
    {
      "@type": "Question",
      "name": "How does PRO Local pickup work with Packlink PRO Shipping?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, when \"Local pickup\" is enabled, PRO treats Packlink pickup methods as local pickup and passes the selected pickup point address to that feature. \"Local pickup\" is off by default."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need to turn on the Packlink PRO Shipping compatibility code?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "No. It loads automatically when Packlink PRO Shipping is active."
      }
    },
    {
      "@type": "Question",
      "name": "Can I hide the Packlink pickup point address in the shipping summary?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, a developer can turn it off with the fc_add_pickup_point_info_as_review_text_lines filter. This filter is on by default and controls whether the summary of the completed shipping section shows the pickup point address."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Packlink PRO Shipping

Fluid Checkout has compatibility code for Packlink PRO Shipping by Packlink Shipping S.L., available since Lite 3.2.3. Fluid Checkout lets customers choose a Packlink pickup point at checkout and requires a selection before they continue. Fluid Checkout PRO includes the same compatibility code and, since PRO 2.2.2, can use the selected Packlink pickup point with its Local pickup feature.

We recommend that you check the Packlink pickup point selection on a staging site before going live. Check home delivery and pickup methods with different postcodes and countries. Try to continue without a pickup point, then select one, change it, and update the checkout. Check the shipping summary and the resulting order, and repeat with a cart that has several packages. With PRO, repeat these checks with "Local pickup" on and off.

## Compatibility with Packlink PRO Shipping

The compatibility code loads automatically when Packlink PRO Shipping is active.

- Pickup point selection: when the customer selects a Packlink pickup method, Lite shows Packlink's pickup point selector, without the image that Packlink normally shows with it. In Packlink PRO Shipping 4.4.7, the button reads "Select Drop-Off Location" or "Change Drop-Off Location".
- Checkout updates: Lite restores the pickup point selector after checkout updates and refreshes the checkout after the customer selects a pickup point.
- Required selection: the customer must select a pickup point before continuing. Otherwise, the customer sees "Selecting a pickup point is required before proceeding."
- Shipping summary: the summary of the completed shipping section shows the address of the selected pickup point.
- Carrier logos: Lite shows the Packlink carrier logo with the shipping method when the Packlink method is set to display its logo. If no logo is available, it uses Packlink's box image.
- PRO Local pickup: when PRO Local pickup is enabled, PRO treats Packlink pickup methods as local pickup and passes the selected pickup point address to that feature. On the cart, PRO does not show its own "choose pickup location" description for Packlink pickup methods.
- Pickup shipping zone: whenever PRO and Packlink PRO Shipping are active, PRO adds the shipping country and postcode to the fields shown for selecting the pickup shipping zone. This applies to all shipping methods, not only Packlink methods.

Lite includes the basic compatibility with Packlink PRO Shipping. PRO adds the use of Packlink pickup points with Local pickup and the shipping country and postcode fields for selecting the pickup shipping zone.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/). Related guides: [Flexible Shipping](https://docs.fluidcheckout.com/compatibility/plugins/flexible-shipping/) and [WooCommerce Correios](https://docs.fluidcheckout.com/compatibility/plugins/correios/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Pickup point selection and pickup point address in the shipping summary | Yes | Included from Lite |
| Carrier logos | Yes | Included from Lite |
| Use of Packlink pickup points with Local pickup | No | Yes, since 2.2.2, when Local pickup is enabled |
| Shipping country and postcode for selecting the pickup shipping zone | No | Yes |

## Recommended settings

No setting turns this compatibility code on or off. It loads automatically when Packlink PRO Shipping is active.

In WP Admin > Fluid Checkout > Settings, under "Local pickup", the PRO setting "Local pickup" is off by default. When PRO Local pickup is enabled, PRO treats Packlink pickup methods as local pickup and uses the selected pickup point address.

## Known issues

- Several packages: if the cart has several packages, the pickup summary and the check for a selected pickup point use the first selected Packlink method. Check the pickup point selection with a cart that has several packages on a staging site before going live.
- Pickup point selector not shown: the selector is skipped if the Packlink PRO Shipping components it needs are unavailable.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `packlink-pro-shipping`.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### What does the compatibility code do for Packlink PRO Shipping?

It lets customers choose a Packlink pickup point at checkout and requires a selection before they continue. It also shows the selected pickup point address in the summary of the completed shipping section, and it can show carrier logos with Packlink shipping methods.

### Is Packlink PRO Shipping compatibility included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Packlink PRO Shipping since 3.2.3. It includes the pickup point selection and carrier logos. Fluid Checkout PRO includes all Lite features. Since PRO 2.2.2, it adds its own compatibility code, which uses Packlink pickup points with Local pickup. PRO also adds the shipping country and postcode fields for selecting the pickup shipping zone.

### Can a customer continue without selecting a Packlink pickup point?

No. If the customer selects a Packlink pickup method, the customer must also select a pickup point. Otherwise, the customer sees "Selecting a pickup point is required before proceeding."

### When do Packlink carrier logos appear at checkout?

The carrier logo appears with the shipping method when the Packlink method is set to display its logo. If no logo is available, Packlink's box image is used.

### How does PRO Local pickup work with Packlink PRO Shipping?

With PRO, when "Local pickup" is enabled, PRO treats Packlink pickup methods as local pickup and passes the selected pickup point address to that feature. "Local pickup" is off by default.

### Do I need to turn on the Packlink PRO Shipping compatibility code?

No. It loads automatically when Packlink PRO Shipping is active.

### Can I hide the Packlink pickup point address in the shipping summary?

Yes, a developer can turn it off with the fc_add_pickup_point_info_as_review_text_lines filter. This filter is on by default and controls whether the summary of the completed shipping section shows the pickup point address.
