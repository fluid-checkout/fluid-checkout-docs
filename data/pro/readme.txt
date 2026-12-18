=== Fluid Checkout for WooCommerce - PRO ===
Contributors: diegoversiani
Tags: woocommerce, checkout, conversion, multi-step, one-page
Requires PHP: 7.4
Requires at least: 6.5
Tested up to: 7.2
Stable tag: 5.1.1
License: Proprietary
License URI: https://fluidcheckout.com/terms/

An even better Fluid Checkout experience for any WooCommerce store. The PRO version provides your store with optimized Cart and Order Received pages, account matching, edit cart items at checkout, and more to come.

== Description ==

An even better Fluid Checkout experience for any WooCommerce store. The PRO version provides your store with optimized Cart and Order Received pages, account matching, edit cart items at checkout, and more to come.

== Installation ==

= Minimum Requirements =

* PHP 7.4 or later
* WordPress 6.5 or later
* WooCommerce 6.5 or later

= Automatic installation =

Log in to your WordPress dashboard, navigate to the Plugins menu and click Add New.

Press the "Upload Plugin" and select the zip file, then click "Install Now".

= Manual installation =

1. Upload Fluid Checkout for WooCommerce - PRO to the `/wp-content/plugins/` directory
2. Activate the plugin through the 'Plugins' menu in WordPress
3. All done.


== Changelog ==

= 5.1.1 - 2026-12-17 =

* Added: Option to update the account details from an order.
* Improved: Save addresses from orders matched to an existing customer as new entries in their address book.
* Improved: Account matching keeps the saved details of existing customers.
* Improved: Account matching links orders to customer accounts only.
* Improved: Access checks for customer orders and account creation on the order received page.
* Improved: Keep the create-account password across checkout reloads without printing it in the page, by storing it encrypted in the session.
* Improved: Skip account passwords and oversized values when saving checkout data to the customer session.
* Improved: "Turn them on" link on the side cart settings preview now opens the Cart settings, where the side cart option is.
* Fixed: Account and save address fields changing for existing customers when the existing account message is disabled.
* Fixed: Text with square brackets entered in the cart not always shown as entered.
* Fixed: Text with square brackets in order notes, addresses and gift messages not always shown as entered.
* Fixed: Continuous cart fragments AJAX requests with themes that sync the WooCommerce blocks cart store, such as Blocksy.
* Fixed: Permission checks when activating Fluid Checkout add-ons from the dashboard.
* Fixed: Pickup point names and addresses with square brackets not always shown correctly.
* Fixed: Text with square brackets entered in the checkout fields not always shown as entered.

= 5.1.0 - 2026-12-14 =

* Bump tested up to WordPress 7.2 and WooCommerce 11.4
* Added: New side cart feature.
* Added: Empty cart state on cart page and side cart keep the full optimized layout.
* Added: Compatibility with theme Synex.
* Added: Compatibility with plugin GLS for WooCommerce (by GLS).
* Added: Compatibility with plugin WCFM - WooCommerce Multivendor Marketplace (by WC Lovers).
* Added: Compatibility with plugin Helcim Commerce for WooCommerce.
* Improved: Compatibility with plugin WebToffee PayPal Express Checkout Payment Gateway for WooCommerce. Update the smart buttons script to support version 1.9.6 of that plugin.
* Improved: Show the required field message for address fields still empty after Google Address Autocomplete fills the address.
* Improved: Cart shipping settings can be filtered with `fc_pro_cart_shipping_settings`. Existing `fc_pro_cart_ajax_settings` callbacks still receive those settings.
* Improved: Compatibility with plugin Klarna Payments for WooCommerce 4.14.
* Improved: Coupon code messages at checkout, including on block themes and with the Astra, Neve, and Woodmart themes.
* Improved: Show the `not-allowed` cursor on links and buttons that do nothing in the live preview.
* Improved: Keep the page content in place in the live preview when switching between pages with and without a scrollbar.
* Improved: Turn off the highlighted background for billing and shipping address sections by default.
* Improved: Show a short inline notice under the Design template options when Split and 1 column are selected, with links to trust badges and widgets. Hide the notice when trust badge widget areas are enabled and sidebars already have widgets.
* Fixed: Compatibility with theme Twenty Twenty-Four. Fix broken layout on the order received and empty cart pages, select fields height and spacing, cart page buttons, product links and cross-sells, extra spacing on the order pay and order received pages, and the edit address buttons. Fix select fields height and extra spacing at checkout, missing spacing above the search field of open select fields, and the order summary Continue button style on mobile.
* Fixed: Compatibility with theme Woodmart. Prevent the sticky cart order summary from briefly sitting under the theme header while scrolling when the site header is shown on the cart page. Prevent the sticky order summary from briefly sitting under the theme header while scrolling when the site header is shown at checkout.
* Fixed: Compatibility with plugin Revolut Gateway for WooCommerce. Hide the place order button on checkout when Apple Pay or Google Pay is selected.
* Fixed: Search icon overlapping the text in the search field for saved addresses at checkout.
* Fixed: Shipping methods based on the customer street address missing rates at checkout when Local Pickup is enabled.
* Fixed: Delivery type options not appearing after entering the shipping address until the checkout page is refreshed.
* Fixed: Width and alignment of the progress bar when using the design templates Minimalist and Split.
* Fixed: Spacing below the distraction free header on the order pay page.
* Fixed: Background of the order details toggle on the order pay page not matching the page background.
* Fixed: Empty cart notice disappearing on the optimized cart page shortly after the page loads.
* Fixed: "Return to shop" button aligned to the right of the empty cart notice on the optimized cart page.
* Fixed: Google API key field squeezed to a tiny width on the Address autocomplete settings when the admin language uses longer button labels.
* Fixed: WooCommerce billing and shipping address fields missing from WordPress admin user profiles when the Address Book feature is disabled.
* Fixed: Pay for order page now follows WooCommerce's default payment method, including selecting none and keeping the method assigned to an order created in the admin.
* Fixed: House number, city and postcode missing from the address filled by Google Address Autocomplete when Google does not know the house number of the selected suggestion.
* Fixed: Result types fields on the Address autocomplete settings showing no options, and their saved values being cleared when saving the settings.
* Fixed: Shipping address empty after switching the delivery type from pickup back to ship when "Same as billing address" is checked and no pickup point was selected.
* Fixed: Filter `fc_pro_display_pickup_shipping_zone_filter_fields` only applied on the first check of each request.
* Fixed: New address entered at checkout lost after switching to a saved address or to the delivery type pickup, and then back.
* Fixed: Selected shipping method changing to another local pickup method when other pages or files are requested during checkout, while the shipping zone fields for local pickup are displayed.
* Fixed: Billing company filled with the pickup point name when billing is displayed after shipping and the delivery type pickup is selected.
* Fixed: Saved address labels not shown on the address book entries at checkout and on the My account addresses page.
* Fixed: Compatibility with WooCommerce Square 5.5.5, which showed "Invalid order." at checkout for guests whose email matched an existing account when Account Matching is enabled.
* Fixed: Compatibility with WooCommerce Square. Stop the checkout update loop caused by Square re-triggering change on the create account checkbox when Address Book is active.
* Fixed: Shipping address missing from orders with both local pickup and other shipping methods.
* Fixed: Pickup location used as the shipping address at checkout after switching the delivery type from pickup to ship on the cart page.
* Fixed: Pickup location used as the shipping address at checkout after switching the delivery type to ship when pickup is the default delivery type.
* Fixed: Shipping state missing at checkout after switching the delivery type from pickup to ship when the pickup location is in another country.
* Fixed: Compatibility with theme Twenty Twenty-One. Checkout radio buttons and checkboxes.
* Fixed: Coupon code Apply button overflowing the coupon code field when the form field height is changed in the design editor (PRO feature).
* Fixed: Two error messages shown below the same checkout field when placing the order fails.
* Fixed: Saved addresses and other values filled by the page being copied to other fields after the live preview reloads.
* Fixed: Keep the country and state selected in the live preview after it reloads.
* Fixed: Background of the guest checkout section separator not matching the background behind it with some design templates and themes.
* Fixed: Duplicate "Enter your address to view shipping options" message on the cart page when no address is entered yet.
* Fixed: Coupon code field includes an autocomplete attribute so browser form checks no longer flag the field.
* Fixed: State and country fields rendered as a hidden input no longer use a label `for` attribute that points at that hidden input. The label is restored when the state field becomes a text box or dropdown.
* Fixed: Address fields filled by autofill being cleared while the checkout is updating, or not triggering a checkout update.
* Fixed: Extra processing on every option read on the site caused by settings profiles.
* Fixed: Shipping and billing postcode no longer cleared by a raced checkout update, which could save the order with zero tax while the ZIP still appeared on the order address.
* Fixed: Fatal error caused by infinite recursion when flushing the object cache while another plugin translates strings using saved options.
* Fixed: Selected shipping method not shown in the order summary and review text with plugins that use custom keys for shipping packages.

= 5.0.1 - 2026-11-19 =

* Fixed: Compatibility with theme Woodmart. Keep the sticky cart order summary below the theme sticky header when the site header is shown on the cart page.
* Fixed: Compatibility with Oxygen 6. Load Breakdance PRO compatibility when Oxygen runs the Breakdance engine, and fix cart, order pay, and order received page templates and styles on themeless Oxygen setups.
* Fixed: Compatibility with plugin Germanized for WooCommerce Pro. Logged-in customers with a saved address no longer hit a memory exhaustion error when the VAT ID field is active.
* Fixed: Compatibility with plugin Loco Translate. Show the bundled Fluid Checkout Lite text domain again so custom `fluid-checkout` translations can be edited or deleted.
* Fixed: Compatibility with plugin Kustom Checkout for WooCommerce (formerly Klarna Checkout). Prevent a fatal error when Kustom Checkout is the selected payment method on checkout. The same issue is fixed for Svea Checkout, Dintero Checkout, PaysonCheckout, and Nets Easy.
* Fixed: Fatal error when switching from a new address back to a saved address at checkout.
* Fixed: Repeated WooCommerce log errors for invalid feature compatibility when bundled Lite is used without a separate Lite install.
* Fixed: Address source and saved address on the cart shipping calculator keeping the previous selection in the live preview.
* Fixed: Honor the Hidden coupon codes position even when WooCommerce coupons are disabled.
* Fixed: Do not show the admin VAT refund notice on same-country orders, or for countries in the reverse charge skip list.
* Fixed: Admin VAT refund notice not being removed, or shown twice, after saving the VAT number on the order edit screen.

= 5.0.0 - 2026-11-08 =

* Added: Bundle Fluid Checkout Lite inside the PRO package. Lite is no longer required for PRO. PRO automatically deactivates legacy Lite and add-ons if they are still active.
* Added: Moved Address Book add-on into PRO.
* Added: Moved Google Address Autocomplete add-on into PRO.
* Added: Moved EU-VAT Assistant into PRO.

* Bump tested up to WooCommerce 11.3
* Added: New feature design customization settings.
* Added: New feature delayed account creation.
* Added: New Local Pickup feature, changed default behavior with support for pickup locations unrelated to shipping zones.
* Added: Support for the Split design template with the 1-column layout on checkout, cart and order received pages.
* Added: Setting to choose a background color for the Split design secondary column.
* Added: Compatibility with theme Purple.
* Improved: Replaced the license system with own Fluid Licenses.
* Improved: License key expiration dates now show in the site timezone.
* Improved: Compatibility with plugin Order Delivery for WooCommerce by Kestrel. Update the delivery date template file to support version 4.0.0 of that plugin.
* Improved: Compatibility with plugin Wawp - OTP Verification, Order Notifications, and Country Code Selector for WooCommerce. Disable the international phone number fields setting and explain why it is forced when that plugin is active.
* Improved: Compatibility with plugin WooCommerce Stripe Gateway. Update express checkout banner template to match upstream skeleton loading behavior while keeping Fluid Checkout layout changes.
* Improved: Compatibility with WooCommerce feature Order Fulfillments. Style the order details fulfillments templates and table layout.
* Improved: Updated replaced templates `cart.php`, `thankyou.php`, and `email-order-details.php` for WooCommerce 11.2.0 compatibility.
* Improved: Filter `fc_pro_pickup_point_address_data` keeps its previous argument order and adds the shipping method object as a fourth argument.
* Improved: Show EU-VAT validation status in Checkout Field Editor Pro custom section review text.
* Fixed: Compatibility with theme TheGem. Display the theme page title on the cart page after the header.
* Fixed: Compatibility with plugin ActiveCampaign for WooCommerce. Fix cart item quantity updates failing for guests without an email address.
* Fixed: Compatibility with plugin Checkout Field Editor PRO by Themehigh. Keep the contact review text and checkout fragments when the editor is unavailable, and skip one invalid section instead of stopping the rest. Fix substeps marked as incomplete when required fields or sections are hidden by conditional rules.
* Fixed: Compatibility with plugin Order Delivery for WooCommerce by Kestrel. Fix delivery date and time frame being cleared when switching shipping methods. Fix time frame keeping the previous selection after changing the date. Fix delivery date section being displayed when no dates are available, or when that plugin is set to show dates for pickups only.
* Fixed: Compatibility with plugin Order Delivery Date Pro for WooCommerce by Tyche Softwares. Fix delivery date fields not being displayed and labels not being applied correctly.
* Fixed: Compatibility with plugin Payment Plugins for Stripe WooCommerce. Fix duplicate express checkout banner and endless skeleton loader on checkout when using Stripe 4.0+.
* Fixed: Compatibility with plugin WooCommerce Stripe Gateway. Fix checkout distraction free template not working when Stripe's express checkout is enabled.
* Fixed: Checkout reload when "Force billing and shipping addresses to the same" must switch between the merged address section and a separate billing step after cart items change whether shipping is needed.
* Fixed: Substep corner styles on the order pay page before JavaScript runs.
* Fixed: Shipping methods section on the cart page staying blocked with a loading overlay after clicking the update button of the shipping calculator without changing the address fields.
* Fixed: Order summary background color missing for guest customers on desktop when using the Split design template.
* Fixed: International phone country names now follow the active site language, including WPML.
* Fixed: Order Delivery estimated time and Points and Rewards redeem message position show a field label.
* Fixed: WooCommerce Subscriptions keeps the default for one shipping methods section until that option is enabled.
* Fixed: PHP deprecation notice across the plugin.
* Deprecated: Filter `fc_pro_is_substep_pickup_location_visible`, use `fc_pro_is_substep_delivery_visible` instead.
* Deprecated: Filter `fc_substep_pickup_point_attributes`, use `fc_substep_delivery_attributes` instead.
* Deprecated: Filter `fc_pro_pickup_point_label_text`, use `fc_substep_title_delivery` instead.
* Deprecated: Action `fc_pro_pickup_point_fields`, use `fc_pro_delivery_fields` instead.
* Deprecated: Filter `fc_substep_pickup_point_text_lines`, use `fc_substep_delivery_text_lines` instead.
* Deprecated: Filter `fc_pro_order_pay_substep_pickup_point_text_lines`, use `fc_pro_order_pay_substep_shipping_method_text_lines` instead.
* Deprecated: Filter `fc_substep_gift_cards_section_title`, use `fc_substep_title_gift_cards` instead.
* Removed: Filter `fc_pro_override_template_with_theme_file`, use `fc_override_template_with_theme_file` from Fluid Checkout Lite instead.
* Removed: Filter `fc_vat_reverse_charge_countries_skip_list_options`, only intended for internal use and now obsolete.
* Removed: Unused filter registration in the compatibility with Amazon Pay.

Address Book
* Added: Moved Address Book add-on into PRO.
* Added: New display layout options for saved addresses (cards, list, dropdown).
* Added: Search field for saved addresses at checkout when many addresses are available.
* Added: New REST API endpoints for address book entries.
* Added: Filters for restricting actions customer can take on their saved address.
* Improved: Update template files and other replacements from WooCommerce.
* Fixed: Select the first available address source when the value saved in the session is no longer offered.
* Fixed: Do not save pickup location into address book when Local Pickup is selected.
* Fixed: Detect local pickup from the selected shipping method when the delivery type is still the default ship value.
* Fixed: "Same as billing address" behavior on the cart shipping calculator.

Google Address Autocomplete
* Added: Moved Google Address Autocomplete add-on into PRO.
* Improved: Disable WooCommerce address autocomplete while Google Address Autocomplete is enabled to avoid conflicting suggestion UIs.

EU-VAT Assistant
* Added: Moved EU-VAT Assistant into PRO.
* Fixed: Prevent fatal errors when loading admin notice styles before plugin features are initialized.
* Fixed: Unlock VAT Assistant settings and remove the promo card when this add-on is active.

[See complete changelog](https://fluidcheckout.com/docs/changelog-fluid-checkout/)
