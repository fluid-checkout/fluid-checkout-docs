---
title: "Brazilian Market on WooCommerce Compatibility"
description: "Fluid Checkout has compatibility code for Brazilian Market on WooCommerce. See CPF and CNPJ checks, the person type, and neighborhood and number fields."
sidebar_label: "Brazilian Market"
slug: /plugins/brazilian-market
---

import Head from '@docusaurus/Head';

<Head>
  <script type="application/ld+json">{JSON.stringify({
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Is Fluid Checkout compatible with Brazilian Market on WooCommerce?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Fluid Checkout has compatibility code for Brazilian Market on WooCommerce, in Lite and PRO. It sets the field order and the Brazilian address format, handles the person type in the step review text and in the billing step completion check, and checks CPF and CNPJ fields as the customer types when instant field validation and the Brazilian Market validation options are on."
      }
    },
    {
      "@type": "Question",
      "name": "Does Fluid Checkout validate CPF and CNPJ fields as the customer types?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes, when instant field validation is on, which is the default, and the matching Brazilian Market validation option is on. CPF is checked only if Brazilian Market validates CPF, and CNPJ only if it validates CNPJ. While typing, CPF is checked from 11 digits and CNPJ from 14 digits."
      }
    },
    {
      "@type": "Question",
      "name": "How does the checkout handle individual and company (pessoa física / jurídica) fields?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "In the step review text, CNPJ and IE are left out for an individual. For a company, CPF and RG are left out and the company is shown. When the Brazilian Market person type option allows both types, the fields of the other person type are not required to complete the billing step."
      }
    },
    {
      "@type": "Question",
      "name": "How are Brazilian address fields shown in the step review sections?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "The person type, number and neighborhood fields are placed by the address format, instead of being listed separately as extra fields. The Brazil address format gets the company after the name, and the billing company is removed from the billing review address data."
      }
    },
    {
      "@type": "Question",
      "name": "Is the Brazilian Market compatibility code in Lite or PRO?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "It is in both. Fluid Checkout Lite includes the code for the field order, the address format, the person type and the CPF and CNPJ checks. Fluid Checkout PRO adds handling for its international phone field and for Google Address Autocomplete."
      }
    }
  ]
})}</script>
</Head>

# Compatibility with Brazilian Market on WooCommerce

Fluid Checkout has compatibility code for Brazilian Market on WooCommerce, in Lite and PRO. The code sets the order of the billing and shipping fields, adjusts the Brazilian address format, and handles the person type in the step review text and in the billing step completion check. When instant field validation and the matching Brazilian Market validation option are on, CPF and CNPJ fields are checked as the customer types.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with Brazilian Market on WooCommerce

- Frontend script: Lite replaces the Brazilian Market frontend script with its own copy. It always turns the Brazilian Market Mailcheck feature off, because it has its own email typo suggestion.
- Field order: Lite sets the order and widths of the billing and shipping fields.
- Person type: the step review text and the billing step completion check take the person type into account.
- Address format: the Brazil address format gets the company after the name.
- Loading: the compatibility code loads only when Brazilian Market on WooCommerce is active.

Brazilian Market on WooCommerce is listed under checkout fields on the [plugins compatible with Fluid Checkout](https://docs.fluidcheckout.com/compatibility/plugins/) list.

![Billing step with the Brazilian Market person type and CPF fields.](./img/brazilian-market-billing-step-person-type-cpf.webp)

## CPF and CNPJ fields with instant field validation

Lite adds validation classes to the billing CPF and CNPJ fields and loads its own script for Brazilian documents.

The CPF and CNPJ checks run only when both of these are true:

- Instant field validation is on. It is on by default.
- The matching Brazilian Market validation option is on. CPF is checked only if Brazilian Market validates CPF, and CNPJ only if it validates CNPJ.

While the customer types, CPF is checked from 11 digits and CNPJ from 14 digits. Saved invalid CPF or CNPJ values get invalid classes when the field is rendered. An invalid CPF or CNPJ keeps the billing step incomplete.

For the field validation of the plugin itself, see [Instant field validation](https://fluidcheckout.com/docs/feature-instant-field-validation/).

![CPF field showing instant validation feedback.](./img/brazilian-market-cpf-instant-validation.webp)

## Person type: individual or company

Brazilian Market can ask whether the customer is an individual or a company. The compatibility code handles the person type in two places:

- Step review text: for an individual, CNPJ and IE are left out. For a company, CPF and RG are left out, and the company is shown.
- Billing step completion: when the Brazilian Market person type option allows both types, the fields of the other person type are not required to complete the billing step.

Hidden optional fields: the person type, CNPJ, IE, CPF, RG and company fields are not hidden behind the "Optional fields" link. See [Hidden optional fields](https://fluidcheckout.com/docs/feature-hidden-optional-fields/).

## Neighborhood, number and address format in the step review sections

- Address format: the Brazil address format gets the company after the name.
- Review address data: the billing company is removed from the billing review address data.
- Extra fields: the person type, number and neighborhood fields are placed by the address format, instead of being listed separately as extra fields in the review text.

For how the step review sections work, see [Saved checkout data and step review sections](https://fluidcheckout.com/docs/feature-saved-checkout-data/).

![Step review section showing a Brazilian address with neighborhood and number.](./img/brazilian-market-step-review-address.webp)

## Shipping phone and company fields

- Shipping phone: when the shipping phone field is enabled, it is added to the Brazilian Market shipping fields. See  [Shipping before billing and shipping phone field](https://fluidcheckout.com/docs/feature-shipping-before-billing/) .
- Company fields: the billing company and the shipping company are not copied between billing and shipping.

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| CPF and CNPJ checks while typing | Yes, with instant field validation and the matching Brazilian Market option on | Same, from Lite code |
| Field order | Sets order and widths of billing and shipping fields | Same, plus PRO adjusts name, phone, cellphone and person type group priorities |
| Person type in review text and billing step completion | Yes | Same, from Lite code |
| International phone field | Not applicable | Turns off the Brazilian Market masked phone input when the PRO international phone field is on, and keeps CPF and CNPJ out of the international phone field handling |
| Google Address Autocomplete | Not applicable | Maps Google address components for Brazil: street to address 1, street number to number, sublocality to neighborhood, and city |

For the PRO address feature, see [Google Address Autocomplete](https://fluidcheckout.com/docs/feature-google-address-autocomplete/).

## Recommended settings

- CPF and CNPJ feedback while typing needs instant field validation on, which is the default, and the Brazilian Market options to validate CPF and validate CNPJ on.
- There is no other Fluid Checkout setting specific to Brazilian Market.

## Known issues

- PayPal Brasil: Lite has separate compatibility code for PayPal Brasil. When no shipping address is needed and the country is Brazil, it copies the billing address data, including the state, to the PayPal Brasil data. It clears that data when the country is not Brazil. If you use PayPal Brasil, place a test order with a Brazilian address on a staging site.

## Get started

[Get Fluid Checkout Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started with Fluid Checkout](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is Fluid Checkout compatible with Brazilian Market on WooCommerce?

Fluid Checkout has compatibility code for Brazilian Market on WooCommerce, in Lite and PRO. It sets the field order and the Brazilian address format, handles the person type in the step review text and in the billing step completion check, and checks CPF and CNPJ fields as the customer types when instant field validation and the Brazilian Market validation options are on.

### Does Fluid Checkout validate CPF and CNPJ fields as the customer types?

Yes, when instant field validation is on, which is the default, and the matching Brazilian Market validation option is on. CPF is checked only if Brazilian Market validates CPF, and CNPJ only if it validates CNPJ. While typing, CPF is checked from 11 digits and CNPJ from 14 digits.

### How does the checkout handle individual and company (pessoa física / jurídica) fields?

In the step review text, CNPJ and IE are left out for an individual. For a company, CPF and RG are left out and the company is shown. When the Brazilian Market person type option allows both types, the fields of the other person type are not required to complete the billing step.

### How are Brazilian address fields shown in the step review sections?

The person type, number and neighborhood fields are placed by the address format, instead of being listed separately as extra fields. The Brazil address format gets the company after the name, and the billing company is removed from the billing review address data.

### Is the Brazilian Market compatibility code in Lite or PRO?

It is in both. Fluid Checkout Lite includes the code for the field order, the address format, the person type and the CPF and CNPJ checks. Fluid Checkout PRO adds handling for its international phone field and for Google Address Autocomplete.
