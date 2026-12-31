---
title: "Cart Abandonment Recovery Pro and Fluid Checkout"
description: "Fluid Checkout has compatibility code for Cart Abandonment Recovery Pro for WooCommerce. See how Lite keeps phone consent, and what PRO adds for phone fields."
sidebar_label: "Cart Abandonment Recovery Pro"
slug: /plugins/cart-abandonment-recovery-pro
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
        "name": "Is compatibility with Cart Abandonment Recovery Pro for WooCommerce included in Fluid Checkout Lite or PRO?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Both. Fluid Checkout Lite has had compatibility code for Cart Abandonment Recovery Pro for WooCommerce since Lite 4.2.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Cart Abandonment Recovery Pro for WooCommerce since PRO 4.0.5."
        }
      },
      {
        "@type": "Question",
        "name": "Do I need to turn on compatibility with this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off."
        }
      },
      {
        "@type": "Question",
        "name": "Is the customer's phone consent kept when the checkout updates?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Yes. Lite saves the customer's consent choice for the checkout session and restores it when the checkout updates. This requires an active license for the cart recovery plugin."
        }
      },
      {
        "@type": "Question",
        "name": "Does this compatibility code cover the free edition of this plugin?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "No. The free edition has a separate folder, woo-cart-abandonment-recovery, which does not load this compatibility code."
        }
      },
      {
        "@type": "Question",
        "name": "How do I use this compatibility code with international phone fields?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "Turn on WP Admin > Fluid Checkout > Settings > \"Phone fields\" > \"Country\" > \"Enable country on phone fields\". It is off by default. SMS or WhatsApp tracking in the cart recovery plugin must also be on, and the cart recovery plugin needs an active license."
        }
      },
      {
        "@type": "Question",
        "name": "Where do I turn on the phone consent checkbox for carts that were not completed?",
        "acceptedAnswer": {
          "@type": "Answer",
          "text": "You enable the consent checkbox and SMS or WhatsApp tracking in the cart recovery plugin. The phone consent and country code changes also require an active license for that plugin."
        }
      }
    ]
  }
)}</script>
</Head>

# Compatibility with Cart Abandonment Recovery Pro for WooCommerce

Fluid Checkout has compatibility code for Cart Abandonment Recovery Pro for WooCommerce, available since Lite 4.2.3. Fluid Checkout keeps the customer's phone consent choice when the checkout updates. Fluid Checkout PRO passes phone numbers from its international phone fields to Cart Abandonment Recovery Pro for WooCommerce. The country selector on PRO phone fields is off by default.

We recommend that you check the checkout on a staging site before going live.

## Compatibility with this plugin

The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns this compatibility on or off.

Phone consent (Lite):

- Lite places the cart recovery plugin's GDPR phone consent checkbox at the end of the shipping fields. If the phone field is elsewhere, such as in a billing-only checkout, Lite places the checkbox after the phone field.
- Lite creates the checkbox if it is missing and removes duplicate checkboxes.
- Lite saves the customer's consent choice for the checkout session and restores it when the checkout updates. Changing the checkbox updates the checkout.

Address summary (Lite): when the customer has given consent, Lite adds the consent message followed by ": Yes" to the shipping address summary, or to the billing address summary when no shipping address is needed. Lite leaves the cart recovery plugin's separate phone country code fields out of those summaries.

The phone consent and country code changes require an active license for the cart recovery plugin and the corresponding feature to be enabled in it. You enable the consent checkbox and SMS or WhatsApp tracking in the cart recovery plugin.

For other compatible plugins, see [Plugin compatibility](https://docs.fluidcheckout.com/compatibility/plugins/).

## Lite vs PRO

| Area | Lite | PRO |
|---|---|---|
| Phone consent checkbox and address summary | Yes | Same, PRO includes all Lite features |
| International phone fields | No dedicated international phone changes | The country selector on PRO phone fields is off by default. When it is on and SMS or WhatsApp tracking is on in the cart recovery plugin, PRO replaces that plugin's country code fields and passes the full phone number and consent value to it |
| Address Book | No dedicated Address Book changes | The Address Book is off by default. For logged-in customers with phone consent on, PRO removes duplicate consent checkboxes and repositions the remaining one when the customer switches shipping addresses or the checkout updates |

## International phone fields and Address Book in PRO

The country selector on PRO phone fields is off by default. When it is on and SMS or WhatsApp tracking is on in the cart recovery plugin, PRO removes that plugin's country code fields and related scripts. PRO passes the full phone number, split into dialing code and national number, and the consent value to the cart recovery plugin, which records them for carts that were not completed.

The Address Book is off by default. For logged-in customers with the Address Book and phone consent on, PRO removes duplicate consent checkboxes and repositions the remaining one when the customer switches shipping addresses or the checkout updates.

## Recommended settings

No setting is specific to this compatibility. The compatibility code loads automatically.

These PRO settings are in WP Admin > Fluid Checkout > Settings:

| Settings section | Setting | Default |
|---|---|---|
| "Phone fields" > "Country" | "Enable country on phone fields" | Off |
| "Address book" | "Enable the address book feature" | Off |

Before going live: on a staging site, select and clear the phone consent checkbox, update the checkout and check the address summary. Repeat with a billing-only checkout. With PRO, check international phone fields and switching between saved addresses if you use those features. Use a test email address and phone number, leave the checkout without ordering, and check the consent and phone number recorded in the cart recovery plugin. The staging site needs an active license for the cart recovery plugin.

## Known issues

- License: the phone consent and country code changes require an active license for the cart recovery plugin and the corresponding feature. Check the license and the consent checkbox on a staging site before going live.
- Plugin folder: the compatibility code loads only when the plugin folder keeps its original name, `woo-cart-abandonment-recovery-pro`. The free edition of this plugin has a separate folder, `woo-cart-abandonment-recovery`, which does not load this compatibility code. Check the plugin folder and the checkout on a staging site before going live.

## Get started

[Get Lite on WordPress.org](https://wordpress.org/plugins/fluid-checkout/) · [Get PRO](https://fluidcheckout.com/pricing/) · [Getting started guide](https://fluidcheckout.com/docs/getting-started-fluid-checkout/)

## Frequently asked questions

### Is compatibility with Cart Abandonment Recovery Pro for WooCommerce included in Fluid Checkout Lite or PRO?

Both. Fluid Checkout Lite has had compatibility code for Cart Abandonment Recovery Pro for WooCommerce since Lite 4.2.3. Fluid Checkout PRO includes all Lite features and has had its own compatibility code for Cart Abandonment Recovery Pro for WooCommerce since PRO 4.0.5.

### Do I need to turn on compatibility with this plugin?

No. The compatibility code loads automatically when this plugin is active in its original folder. There is no admin setting that turns it on or off.

### Is the customer's phone consent kept when the checkout updates?

Yes. Lite saves the customer's consent choice for the checkout session and restores it when the checkout updates. This requires an active license for the cart recovery plugin.

### Does this compatibility code cover the free edition of this plugin?

No. The free edition has a separate folder, woo-cart-abandonment-recovery, which does not load this compatibility code.

### How do I use this compatibility code with international phone fields?

Turn on WP Admin > Fluid Checkout > Settings > "Phone fields" > "Country" > "Enable country on phone fields". It is off by default. SMS or WhatsApp tracking in the cart recovery plugin must also be on, and the cart recovery plugin needs an active license.

### Where do I turn on the phone consent checkbox for carts that were not completed?

You enable the consent checkbox and SMS or WhatsApp tracking in the cart recovery plugin. The phone consent and country code changes also require an active license for that plugin.
