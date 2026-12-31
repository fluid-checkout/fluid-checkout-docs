---
title: "WooCommerce PDF Invoices and Packing Slips Compatibility"
description: "Fluid Checkout has compatibility code for PDF Invoices & Packing Slips. See the billing address handling, PRO packing slip messages, and Lite and PRO details."
sidebar_label: "PDF Invoices & Packing Slips"
slug: /plugins/woocommerce-pdf-invoices-packing-slips
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with PDF Invoices & Packing Slips by WPOvernight?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for PDF Invoices & Packing Slips. Lite leaves the phone number out of the billing address printed by the plugin. PRO can print a message box on its packing slips, which can show the customer's gift message."
      }
    },
    {
      "@type": "Question",
      "name": "Can gift messages be printed on packing slips from PDF Invoices & Packing Slips?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "With PRO, when the packing slips integration is on, a message box is printed on the packing slip. For orders with a gift message, the box shows the gift message, the sender and a gift icon, and your information message is printed below the box. See Gift messages for the settings."
      }
    },
    {
      "@type": "Question",
      "name": "Does the EU VAT number collected with PRO appear on PDF invoices?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The EU VAT feature adds the VAT number at the end of the WooCommerce formatted billing address. It also adds a reverse charge row to the order totals, just before the order total, only on VAT exempt orders. PDF Invoices & Packing Slips prints the billing address and the order totals from WooCommerce, so the VAT number should appear at the end of the billing address on invoices, and on packing slips when the billing address is shown, and the reverse charge row should appear in the invoice totals of VAT exempt orders. Generate a test invoice on a staging site to check it."
      }
    },
    {
      "@type": "Question",
      "name": "Does PRO also have compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. PRO has separate compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge, which uses the same packing slips settings and prints the message box on its packing slips. Check the SkyVerge plugin's current status before you use it."
      }
    },
    {
      "@type": "Question",
      "name": "Do I need PRO for the packing slip message box?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. The message box on packing slips is a PRO feature, and the packing slips integration is off by default. Lite handles the phone number in the billing address on the plugin's documents."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with PDF Invoices & Packing Slips for WooCommerce

Fluid Checkout has compatibility code for PDF Invoices & Packing Slips for WooCommerce, the plugin by WPOvernight. Lite handles the phone number in the billing address on its documents. PRO can print a message box on its packing slips, which can show the customer's gift message.

We recommend that you generate a test invoice and packing slip on a staging site before going live.

## Compatibility with PDF Invoices & Packing Slips for WooCommerce

- Billing address: Lite adds the phone number to WooCommerce formatted addresses. For the billing address printed by PDF Invoices & Packing Slips, Lite leaves the phone number out while the address is built, then turns it back on.
- Packing slips: when the PRO packing slips integration is on, PRO prints a message box on the packing slip, before the order details. Orders with a gift message show the gift message, the sender ("From") and a gift icon in the box, and your information message is printed below the box. Orders without one show your information message in the box. The tag  `[siteurl]`  in that message prints your site URL.
- Gift message in order details: if the PRO option "Gift message in order details" is on, the separate message box is skipped for this plugin.
- Invoices: PRO does not print the message box on invoices.

The compatibility code loads only when PDF Invoices & Packing Slips is active.

For gift messages, the packing slip message box and the "Gift message in order details" option, see [Gift messages](https://fluidcheckout.com/docs/feature-gift-messages/).

![Packing slip from PDF Invoices & Packing Slips with the PRO message box showing a gift message, next to the checkout gift message field.](./img/pdf-invoices-packing-slip-gift-message-box.webp)

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Phone number in the billing address on documents | Left out of the billing address printed by this plugin | Same, from Lite code |
| Message box on packing slips | Not in Lite | Printed when the PRO packing slips integration is on. Can show the gift message |
| "Gift message in order details" | Not applicable | Skips the separate message box for this plugin |
| Message box on invoices | Not applicable | Not printed |

## EU VAT number on invoices

The EU VAT feature is part of PRO. It adds the VAT number at the end of the WooCommerce formatted billing address. It also adds a reverse charge row to the order totals, just before the order total, only on VAT exempt orders. PDF Invoices & Packing Slips prints the billing address and the order totals from WooCommerce, so the VAT number should appear at the end of the billing address on invoices, and on packing slips when the billing address is shown, and the reverse charge row should appear in the invoice totals of VAT exempt orders. Generate a test invoice on a staging site to check it.

Fluid Checkout has no code that targets this plugin for VAT. See [EU-VAT Assistant](https://fluidcheckout.com/docs/feature-eu-vat-assistant/).

## Recommended settings

To print the message box on packing slips (PRO):

1. Go to WP Admin > Fluid Checkout > Settings > Integrations.
2. In the "Packing slips" section, check "Packing slips" ("Enable optimized packing slips templates"). It is off by default.
3. Optionally, enter your information message in the text area for the message printed on the packing slips.
4. Save the changes.

The "Packing slips" section only appears when PDF Invoices & Packing Slips, or WooCommerce Print Invoices/Packing Lists by SkyVerge, is active.

![Integrations settings card in WP Admin > Fluid Checkout > Settings, showing the Packing slips section with the "Packing slips" option.](./img/pdf-invoices-packing-slips-integrations-settings.webp)

## Known issues

- Custom PDF templates: templates that remove the hooks used by the compatibility code may not show the message box. Custom templates that build the address or totals differently are not covered. Check the printed result on a staging site if you use a custom template.

## Frequently asked questions

### Is Fluid Checkout compatible with PDF Invoices & Packing Slips by WPOvernight?

Fluid Checkout has compatibility code for PDF Invoices & Packing Slips. Lite leaves the phone number out of the billing address printed by the plugin. PRO can print a message box on its packing slips, which can show the customer's gift message.

### Can gift messages be printed on packing slips from PDF Invoices & Packing Slips?

With PRO, when the packing slips integration is on, a message box is printed on the packing slip. For orders with a gift message, the box shows the gift message, the sender and a gift icon, and your information message is printed below the box. See [Gift messages](https://fluidcheckout.com/docs/feature-gift-messages/) for the settings.

### Does the EU VAT number collected with PRO appear on PDF invoices?

The EU VAT feature adds the VAT number at the end of the WooCommerce formatted billing address. It also adds a reverse charge row to the order totals, just before the order total, only on VAT exempt orders. PDF Invoices & Packing Slips prints the billing address and the order totals from WooCommerce, so the VAT number should appear at the end of the billing address on invoices, and on packing slips when the billing address is shown, and the reverse charge row should appear in the invoice totals of VAT exempt orders. Generate a test invoice on a staging site to check it.

### Does PRO also have compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge?

Yes. PRO has separate compatibility code for WooCommerce Print Invoices/Packing Lists by SkyVerge, which uses the same packing slips settings and prints the message box on its packing slips. Check the SkyVerge plugin's current status before you use it.

### Do I need PRO for the packing slip message box?

Yes. The message box on packing slips is a PRO feature, and the packing slips integration is off by default. Lite handles the phone number in the billing address on the plugin's documents.
