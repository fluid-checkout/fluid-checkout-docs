# Changelog

All notable changes to this project will be documented in this file and the plugin's readme.txt file.

To avoid duplicate work, changes are first added to the [plugin's readme.txt file](https://github.com/fluid-checkout/fluid-checkout-pro/blob/main/readme.txt), then after a few iterations, they are moved to this file.

The format is based on the [WordPress plugin readme file standard](https://developer.wordpress.org/plugins/wordpress-org/how-your-readme-txt-works/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Given a version number MAJOR.MINOR.PATCH, increments are made to:

- MAJOR version when incompatible API changes are introduced,
- MINOR version when new functionality is added in a backwards compatible manner, and
- PATCH version when backwards compatible bug and security fixes are made.

Additional labels for beta builds are available as extensions to the MAJOR.MINOR.PATCH format (ie. 1.5.0-beta-1).


# CHANGES

[See latest changes in the plugin's readme.txt](https://github.com/fluid-checkout/fluid-checkout-pro/blob/main/readme.txt)

= 4.0.7 - 2026-10-26 =

* Added checks whether the plugin is active before loading it, preparing for the upcoming release of Lite and PRO 5.0.

= 4.0.6 - 2026-08-19 =

* Bump tested up to WordPress 7.1+
* Added: Compatibility with theme Sober (by Uixthemes).
* Added: Compatibility with plugin B2BKing.
* Added: Compatibility with plugin Order Delivery Date Pro for WooCommerce by Tyche Softwares.
* Improved: Update replacement files for Revolut Gateway for WooCommerce.
* Improved: Compatibility with plugin WooCommerce Subscriptions. Add option to show only one shipping methods section for subscription orders.
* Fixed: Compatibility with theme Shoptimizer. Fix misplaced quantity field layout caused by theme quantity-nav markup conflicting with Fluid Checkout Pro quantity spinners.
* Fixed: International phone field country flag not being automatically selected when limiting countries to those allowed for shipping or billing.
* Fixed: Precise phone number validation no longer sends checkout back to the shipping address after refresh for US and similar numbers.
* Fixed: Fatal error when using international phone number fields with 3rd-party plugins that request the checkout address fields multiple times during the checkout initialization.

= 4.0.5 - 2026-07-26 =

* Bump tested up to WordPress 7.0.2 and WooCommerce 10.9.4
* Fixed: Compatibility with theme Twenty Twenty-Five.
* Added: Compatibility with theme Talemy by ThemeSpirit
* Added: Compatibility with plugin Cart Abandonment Recovery Pro. Fix compatibility issues when using international phone fields with SMS or WhatsApp abandonment tracking.
* Improved: Compatibility with plugin WooCommerce Delivery & Pickup Date Time Pro (by CodeRockz).
* Improved: Update Fluid Checkout template files to the current latest versions from WooCommerce.
* Improved: Set allowed countries to specific international phone number fields using the field attribute `data-intl-tel-allowed-countries`.
* Fixed: Compatibility with plugin Delivery & Pickup Date Time for WooCommerce (by CodeRockz). Fix delivery information not being displayed correctly on the order pay page.
* Fixed: Compatibility with plugin Order Delivery for WooCommerce by Kestrel. Fix order delivery details fields not being displayed when local pickup method is selected. Move delivery details information to the appropriate section on the optimized order received page.
* Fixed: Compatibility with plugin Buy One Get One Free (by Oscar Gare). Fatal error when using version 6.0 and later of that plugin.
* Fixed: Compatibility with plugin Extra Product Options & Add-Ons for WooCommerce. Fixed Advanced Display mode breaking quantity updates on cart and checkout, removed duplicate edit options link on cart, and fixed empty option labels showing on order pages.
* Fixed: Layout and style issues when using the Split Design Template.
* Fixed: Billing address being hidden on the order pay page when positioned as a sub-step before the payment section.
* Fixed: Pickup point address not being displayed on the order pay page when a local pickup method is selected.
* Fixed: Billing address section not visible on checkout when using the billing address position "As a sub-step before/after the shipping address section" and the cart does not need shipping.

= 4.0.4 - 2026-05-26 =

* Bump tested up to WordPress 7.0 and WooCommerce 10.8.0
* Improved: Allow opening the order summary popup/dropdown on the cart page when using the distraction free header template in the same way as on the checkout page.
* Fixed: Show shipping costs on cart page when option to hide shipping at cart is selected but there are already shipping costs applied to the cart.

= 4.0.3 - 2026-04-23 =

* Improved: Add CSS variables for product image sizes on the cart page.
* Fixed: Compatibility with plugin WooCommerce PayPal Payments. Fix place order button disabled on the order pay page.
* Fixed: Non-logged user verification for order pay page. Additional fixes.

= 4.0.2 - 2026-04-21 =

* Improved: Update Fluid Checkout template files to the current latest versions from WooCommerce.
* Fixed: Non-logged user verification for order pay page.

= 4.0.1 - 2026-04-07 =

* Bump tested up to WooCommerce 10.6.1
* Improved: Update international phone number code library (intl-tel-input) to its latest available version.
* Fixed: Compatibility with plugin WooCommerce Smart Coupons. Fix coupons section alignment when using the split design template.
* Fixed: Compatibility with plugin Authorize.net. Fix width of express payment buttons.
* Fixed: Order summary layout issue when displayed in the sidebar on the order received page.
* Fixed: Alignment of the progress bar with the content section on one-column layout when also using the minimalist design template.
* Fixed: Always replace the account creation fragment to prevent it from staying visible when an account match is found for the email provided.
* Fixed: Distraction free header staying offset when WP admin bar is scrolled out of view on the cart page.

= 4.0.0 - 2026-03-10 =

* BREAKING CHANGES - Minimum required version for Fluid Checkout Lite is 4.2.0 for this add-on to work. Please make sure you update Fluid Checkout Lite to 4.2.0+ to continue using this add-on.

* Bump tested up to WooCommerce 10.6.0
* Added: New feature for displaying order summary before the checkout steps on mobile devices on the checkout and order pay pages.
* Added: New feature for one column layout on checkout, cart and order pay pages.
* Added: New feature for precise international phone number validation.
* Fixed: International phone number validation behavior on page load.
* Fixed: Fatal error in rare cases when using the Local Pickup feature and the Address Book add-on.

= 3.1.6 - 2026-02-26 =

* Bump tested up to WooCommerce 10.5.2
* Added: Compatibility with plugin Gift Cards - Coupon Input (by SomewhereWarm).
* Improved: Compatibility with plugin WooCommerce Smart Coupons.
* Improved: Compatibility of the International Phone Number feature styles with some themes.
* Fixed: Compatibility with plugin Germanized PRO. Prevent fatal errors when Germanized PRO is active but its features are not loaded because it is missing dependencies.

= 3.1.5 - 2026-02-26 =

* Version number skipped to match with Lite plugin.

= 3.1.4 - 2025-12-05 =

* Bump tested up to WordPress 6.9 and WooCommerce 10.3.6
* Added: Compatibility with plugin Kustom Checkout for WooCommerce (formerly Klarna Checkout for WooCommerce).
* Added: Compatibility with plugin SMS for WooCommerce by Zorem.
* Added: Compatibility with plugin SUMO Subscriptions.
* Added: Compatibility with plugin WooCommerce Buy One Get One Free by Oscar Gare.
* Added: Compatibility with plugin WooCommerce Smart Coupons.
* Improved: Add new filter `fc_pro_enable_cart_display_items_unit_price` to allow removing the product unit price from cart items list on the cart page.
* Fixed: Order received page wide layout issues.
* Fixed: Compatibility with theme Flatsome. Fix page content width on the cart page.
* Fixed: Hidden position option for the coupon code section on the checkout page not working as expected.
* Fixed: Compatibility with plugin Revolut Gateway for WooCommerce. Fix script overrides not working due to handle name changes and update their version.
* Fixed: Compatibility with plugin WooCommerce Delivery Slots by Iconic. Fix field styles. Fix endless loading of delivery slot fields when manually positioned.
* Fixed: Compatibility with plugin WooCommerce Order Delivery. Fix delivery date step missing on checkout page.
* Fixed: Compatibility with plugin WooCommerce Stripe Gateway. Fix express checkout buttons position on the checkout page.
* Fixed: Compatibility with plugin Germanized for WooCommerce. Fix fatal error when DHL integration is not active.
* Fixed: JavaScript errors triggered by inline scripts when minified.

= 3.1.3 - 2025-10-28 =

* Fixed: Use of deprecated asset handles in WooCommerce 10.3.0+
* Fixed: Wrong `not-allowed` cursor and other styles being applied to readonly fields of various types.

= 3.1.2 - 2025-10-21 =

* Bump tested up to WooCommerce 10.2.2
* Added: Compatibility with theme Kiosko.
* Added: Compatibility with theme Listable.
* Added: Compatibility with theme Twenty Twenty-Two.
* Added: Compatibility with plugin Advanced Flat Rate Shipping For WooCommerce Premium.
* Added: Compatibility with plugin BRT Fermopoint.
* Added: Compatibility with plugin Flat Rate Shipping Method for WooCommerce.
* Added: Compatibility with plugin Estimated Delivery Date Plugin For WooCommerce.
* Added: Compatibility with plugin Koala Google reCAPTCHA for WooCommerce.
* Added: Compatibility with plugin Min Max Step Quantity Limits Manager for WooCommerce.
* Fixed: Compatibility with theme Woodmart. Fix fatal error caused by changes on the theme code on theme version 8.3+.
* Fixed: String position marks in Serbian translations.
* Fixed: Product quantities did not trigger update in some cases, especially when clicking quantity spinner buttons.

= 3.1.1 - 2025-08-22 =

* Fixed: Order summary and side bar section not interactive because of transparent pseudo element on top of it.

= 3.1.0 - 2025-08-17 =

* Bump tested up to WordPress 6.8.2 and WooCommerce 10.1.0
* Added: New feature progress bar style options.
* Added: Compatibility with theme Avanam.
* Added: Compatibility with theme Bookshelf.
* Added: Compatibility with theme Cartzilla.
* Added: Compatibility with theme Ireca.
* Added: Compatibility with theme Neighborhood.
* Added: Compatibility with theme Sahel.
* Added: Compatibility with theme Seese.
* Added: Compatibility with plugin FooEvents for WooCommerce.
* Added: Compatibility with plugin TemplateMela Core.
* Added: Compatibility with plugin TemplateMela Autorapid.
* Added: Compatibility with plugin WooCommerce EU Vat & B2B.
* Improved: Compatibility with theme Betheme.
* Improved: Compatibility with theme Enfold.
* Improved: Add verbose loading indicator on add to cart buttons in the cart cross-sells section while processing.
* Improved: Update cart fragments when an item is removed from the cart using the mini cart widget from the site header.
* Fixed: Compatibility with theme Woodmart. Fix checkout steps section style. Fix manual "Free gifts" section not working correctly.
* Fixed: Compatibility with plugin Checkout Field Editor PRO by Themehigh. Dynamically apply conditional rules on checkout update requests for conditional fields and sections.
* Fixed: Compatibility with plugin Elementor PRO. Prevent the cart items table from replacing the mini cart template contents from Elementor PRO.
* Fixed: Compatibility with plugin Payment Plugins for PayPal WooCommerce. Fix AJAX requests for PayPal express checkout not being compatible with some Fluid Checkout settings.
* Fixed: Compatibility with plugin WooCommerce Delivery Slots by Iconic. Fix datepicker fields visibility and behavior when using shipping method based delivery slots.
* Fixed: Missing page header on cart page when using the distraction-free header template.
* Fixed: Show order overview section on email previews.
* Fixed: Styles for address sections on email messages when optimized email layout is enabled.

= 3.0.7 - 2025-06-18 =

* Fixed: Compatibility with plugin WooCommerce Delivery Slots by Iconic (Free and Premium). Prevent PHP error when trying to determine if the product needs shipping on certain pages.
* Fixed: PHP error on cart page when trying to add a coupon code depending on the position of the coupon code section.

= 3.0.6 - 2025-06-10 =

* Bump tested up to WooCommerce 9.9.3
* Added: Support for modern email design for transactional emails.
* Added: Compatibility with theme Nyture.
* Added: Compatibility with theme Twenty Twenty-Five.
* Added: Compatibility with plugin Min Max Step Quantity Limits Manager for WooCommerce Pro (by WPFactory). Set number of decimal places for products based on the plugin settings.
* Added: Compatibility with plugin WooCommerce Delivery Slots by Iconic. Compatibility with newer versions of the plugin, probably from version 2.0+, however tested with version 2.7.1.
* Improved: Compatibility with plugin Germanized for WooCommerce. Show "DHL Preferred delivery" section as a new step on the checkout page.
* Improved: Compatibility with plugin WooCommerce Stripe Gateway. Remove extra spacing and border from the payment fields on the order pay page.
* Improved: Filter `fc_pro_pickup_point_address_data` now passes in parameters `$chosen_method` and `$package_index`.
* Fixed: Compatibility with plugin Breakdance. Fix style issues with recent versions of Breakdance.
* Fixed: Coupon code fragments not being updated on cart page.
* Fixed: Compatibility plugin Dintero. Support for new popout and embed Dintero checkout flow options.
* Fixed: Compatibility with plugin Nets/Nexi Checkout (formerly Dibs). Fix integration with Redirect and Overlay checkout flow options.
* Fixed: Billing address being hidden on the order pay page when positioned as a sub-step before the payment section.
* Fixed: Duplicate AJAX requests being triggered when removing items from the cart.
* Fixed: RTL styles for compatibility with various themes and plugins.
* Fixed: International Phone Number field appearence on edit address page.
* Fixed: Cached pickup location address data retrieving the previously selected location. Not address is set to the current selected location on the first attempt.

= 3.0.5 - 2025-05-03 =

* Bump tested up to WordPress 6.8.1 and WooCommerce 9.8.3
* Added: Compatibility with theme Twenty Twenty-Four.
* Added: Compatibility with plugin BOX NOW Delivery Croatia.
* Added: Compatibility with plugin Tamara Checkout.
* Improved: Add new option to enable `Order confirmation` page template for block-based themes. Defaults to disabled.
* Improved: Layout for the downloads table on order details pages on mobile devices.
* Fixed: Should not set billing address forced to same as shipping when cart does not need shipping. Fixes compatibility issue with the Address Book add-on.
* Fixed: Issues when trying to update cart item quantities on the cart page when the cart table is output to the page more than once.

= 3.0.4 - 2025-04-15 =

* Bump tested up to WooCommerce 9.8.1
* Added: Compatibility with theme LeadEngine.
* Added: Compatibility with theme NewStore.
* Added: Compatibility with theme YITH Proteo.
* Improved: Rename inline validation message classes to avoid conflicts with other plugins.
* Improved: Compatibility with plugin WooCommerce Order Delivery. Fixed datepicker field validation issues and endless loading.
* Improved: Compatibility with plugin Checkout Field Editor for WooCommerce Pro by ThemeHigh. Adjust behavior and visibility of optional fields when "display rules" are applied. Fix positioning issues for custom field sections.
* Fixed: Compatibility with plugin WooCommerce Subscriptions. Fixed error with International Phone Number field value extraction for renewal orders on the checkout page.
* Fixed: Compatibility with plugin WooCommerce PayPal Payments. Change context to classic Cart form so scripts work properly with Fluid Checkout.
* Fixed: Content separator line appearing on empty cart page when using "Split" design template.
* Fixed: Spacing for elements above the order summary section on cart page.

= 3.0.3 - 2025-03-17 =

* Bump tested up to WooCommerce 9.7.1
* Added: Automatic translations for all 83 languages supported by WordPress, and Deepl or Google Translate.
* Added: Compatibility with theme The7.
* Fixed: Shipping address not retaining when switching to local pickup shipping method and back.

= 3.0.2 - 2025-02-24 =

* Bump tested up to WordPress 6.7.2 and WooCommerce 9.6.2
* Added: Compatibility with theme Rehub.
* Added: Compatibility with theme Motta.
* Added: Compatibility with plugin Revolut Gateway for WooCommerce.
* Added: Compatibility with plugin The Plus Addons for Elementor - Pro.
* Improved: Compatibility with theme Shoptimizer. Fixed `z-index` position for mobile menu and menu overlay, fix relative sticky elements for header layouts.
* Improved: Compatibility with theme Woodmart. Remove duplicate Free Gifts section.
* Improved: Compatibility with plugin Germanized for WooCommerce.
* Improved: Compatibility with plugin WooPayments. Fixed layout breaking when WooPayments payment method is selected on the Order Pay page.
* Improved: Compatibility with plugin WooCommerce Stripe Gateway. Fix Stripe payment method not working on the Order Pay page, and position for express checkout buttons on the checkout page.
* Improved: Compatibility with plugin WooCommerce PayPal Payments.
* Improved: Automatically select country for phone number fields if only one country is allowed for either shipping or billing.
* Improved: Restore the form element id for the order pay page to `#order_review` for better compatibility with other plugins.
* Fixed: Shipping method wrongly considered a local pickup when that was not the case, causing issues with the shipping address information.
* Fixed: International Phone Number not working when selling/shipping to a single country and the option to show only allowed countries is selected.
* Fixed: International Phone Number not filtering only allowed countries when other plugins change the fields settings, such as Checkout Field Editor.
* Fixed: Layout styles causing sticky header for some themes to not get sticky.
* Fixed: Custom translation files from Loco Translate not loading correctly.

= 3.0.1 - 2025-01-07 =

* Bump tested up to WooCommerce 9.5.1
* Added: Option to set form fields font size to 16px and avoid automatic zoom in issue on some mobile browsers.
* Added: Option to only show allowed countries for shipping or billing for the International Phone Number feature.
* Added: Filter `fc_pro_cart_item_quantity_input_readonly_enabled` to set cart item quantity fields as readonly.
* Added: Compatibility with theme Loobek.
* Added: Compatibility with plugin Debloat by asadkn.
* Added: Compatibility with plugin Uncanny Groups for LearnDash.
* Improved: Compatibility with plugin Extra Product Options & Add-Ons for WooCommerce. Update how text for edit options button is retrieved for newer versions of that plugin.
* Improved: Changed wording for the Account Matching for order being associated with existing accounts.
* Fixed: Compatibility with theme Shoptimizer. Fix layout of the header when using some header variations from the theme, and restore the padlock icon on proceed to checkout and place order buttons.
* Fixed: Cart item quantity not updating correctly every time on mobile devices.
* Fixed: International Phone Number field losing selected country in some circunstances.
* Fixed: Make options for the action link on order summary independent of the feature checkout edit cart at checkout.
* Fixed: Prevent updating cart items quantity when value is empty, allowing customers enough time to set a value. Otherwise, restore the previous value if action seems cancelled.
* Fixed: Prevent horizontal scroll on IE, EDGE and Safari.
* Fixed: PHP deprecated warnings on the new Order Pay feature.
* Fixed: Fix error when trying to remove phone number from address data in some cases.
* Fixed: Fatal error when trying to change the translation file loaded for language variations on versions of WordPress prior to 6.6.0.

= 3.0.0 - 2024-12-11 =

* BREAKING CHANGES - Minimum required version for Fluid Checkout Lite is 4.0.0 for this add-on to work. Please make sure you update Fluid Checkout Lite to 4.0.0+ to continue using this add-on.

* Bump tested up to WordPress 6.7.1 and WooCommerce 9.4.3
* Added: New feature for Optimized Order Pay pages.
* Added: Moved compatibility with plugin Delivery & Pickup Date Time for WooCommerce (free and PRO) by CodeRockz from Fluid Checkout Lite to PRO.
* Added: Option to hide coupon code fields on the checkout page, so it can be used only on the cart page.
* Added: Compatibility with theme Colibri WP.
* Added: Compatibility with plugin CartBounty Pro - Save and recover abandoned carts for WooCommerce.
* Added: Compatibility with plugin Save and Share Cart for WooCommerce.
* Improved: Compatibility with theme Woodmart. Fix layout issue when free shipping bar feature from theme is disabled, and with versions 8.0+ of the theme.
* Improved: Compatibility with plugin WooCommerce Amazon Pay. Set the shipping and billing address values on checkout with data from Amazon when logged in.
* Improved: Move cart items table to a separate template file.
* Improved: Only update the cart items table when refreshing fragments on the cart page, instead of replacing the entire cart form.
* Fixed: Missing RTL style files for design templates.
* Fixed: Duplicate use of hooks `fc_pro_cart_before_order_review` and `fc_pro_cart_after_order_review`, causing widgets to be displayed twice on the cart page.
* Fixed: Cart page layout breaking when the coupon code section position is set to "Before the order summary".
* Fixed: How the plugin translation files are loaded. Fixes issue with WordPress 6.7 and Loco Translate not loading the correct translations.
* Fixed: Compatibility with plugin WooPayments (WooCommerce Payments). Express checkout payments not processing because of additional required fields such as the shipping phone field.
* Fixed: Express checkout orders not processing because shipping method was not selected correcly when option to prevent automatic selection of shipping method is enabled in the plugin settings.
* Removed: Deprecated parameters `$is_sidebar_widget` from action hooks `fc_pro_cart_before_order_review`, `fc_pro_cart_before_order_review_inside`, `fc_pro_cart_order_review_sidebar_before_actions`, `fc_pro_cart_after_order_review_inside`, `fc_pro_cart_after_order_review`.

= 2.2.5 - 2024-11-27 =

* Fixed: International phone number fields blocking access to other fields after focusing on them. Also fixed other behavior of the international phone fields component.

= 2.2.4 - 2024-11-14 =

* Bump tested up to WordPress 6.7 and WooCommerce 9.4.1
* Added: Compatibility with theme Uncode.
* Added: Compatibility with plugin WooCommerce Gift Cards.
* Added: Compatibility with plugin Free Gifts for WooCommerce.
* Added: Privacy data managers for gift messages saved to customer orders.
* Improved: Compatibility with theme Woodmart. Added compatibility with the Free Gifts feature of the theme.
* Improved: Updated the International Phone Number component to its latest version, with some improvements of the layout and design for the phone number fields.
* Fixed: Compatibility with plugin WooCommerce Points and Rewards. Fix PHP warnings when trying to access resources from this plugin.
* Fixed: Only apply changes to order item meta html on the order received and view order details pages.
* Fixed: Text domain for translatable strings on address sections for the order details pages.

= 2.2.3 - 2024-10-10 =

* Bump tested up to WooCommerce 9.3.3
* Added: Compatibility with theme Kapee.
* Added: Compatibility with plugin Woo All Products For Subscriptions.
* Added: Stripe Payment Gateway for WooCommerce by FunnelKit.
* Added: Option to define which address to save as the shipping address when using a local pickup shipping method.
* Added: New filter `fc_pro_cart_action_label_continue_shopping` to allow developers to change the "continue shopping" links text.
* Improved: Set all Javascript assets to be loaded at the page footer and defered for better page loading performance.
* Improved: Set the selected pickup location as the shipping address for some payment methods, regardless of what address is selected to be saved for the new plugin option.
* Improved: Add new CSS variables for customizing the coupon code elements and coupon section.
* Improved: Output custom CSS variables values to email styles.
* Fixed: Do not save or show local pickup address for orders that does not require physical delivery.

= 2.2.2 - 2024-09-12 =

* Bump tested up to WordPress 6.6.2 and WooCommerce 9.2.3
* Added: Compatibility with theme Porto.
* Added: Compatibility with plugin Up2pay e-Transactions.
* Added: Compatibility with plugin VerifyPass.
* Added: Compatibility with plugin Packlink PRO Shipping.
* Improved: Compatibility with Apple Pay/Google Pay Express Checkout payments with some plugins. Ignore additional required fields when purchasing with an Express Checkout payment button.
* Fixed: Compatibility with plugin WooCommerce PDF Invoices & Packing Slips (by WPOvernight). Fix gift message not being displaying in the packing slips documents.
* Fixed: Layout of cart items table on the cart page when product names are short.
* Fixed: Fix styles for product images on the cart page at first load when a `picture` or `div.thumbnail` element is used.
* Fixed: Javascript error when trying to scroll the page to show error messages on the cart page.
* Fixed: Trigger update cart items on the checkout page when some custom cart item fields are changed.

= 2.2.1 - 2024-08-22 =

* Bump tested up to WordPress 6.6.1 and WooCommerce 9.2.1
* Added: Translation to Czeck (Czeck Republic).
* Added: Compatibility with plugin GLS Shipping for WooCommerce.
* Added: Option to choose number of cross sell items to show on the cart page.
* Improved: How compatibility with WooCommerce features is declared.
* Fixed: Output the option "billing same as shipping" as a hidden field when using option to force shipping and billing addresses to be the same.
* Fixed: Apply permissions for viewing order received details also for registered customers using new hooks.
* Fixed: Change the way plugin compatibility classes are loaded to work also on multisite installations.
* Fixed: Fatal error on order details pages when trying to display product image for a product that was deleted. Display the product image placeholder instead.
* Fixed: Untranslatable strings originated from WooCommerce.

= 2.2.0 - 2024-08-02 =

* Bump tested up to WordPress 6.6.1 and WooCommerce 9.1.4
* Added: Compatibility with plugin Mondial Relay - WordPress.
* Added: Compatibility with plugin Shipit.
* Added: Compatibility with plugin WooCommerce Carrier Agents.
* Added: Compatibility with plugin WooPayments (WooCommerce Payments). Add support for express checkout buttons.
* Improved: Compatibility with theme Avada.
* Improved: Compatibility with theme Ocean WP.
* Improved: Compatibility with theme Hello Elementor.
* Improved: Moved template files used to display customer addresses on email notifications from Fluid Checkout PRO to Lite.
* Fixed: Same addresses being used for express payments when processing order from other pages other than the checkout page when forcing shipping and billing as a single address section.
* Fixed: Alignment and spacing for Express Checkout buttons when using multiple plugins compatible with this feature.

= 2.1.10 - 2024-07-03 =

* Bump tested up to WooCommerce 9.0.2
* Added: Compatibility with theme Konte.
* Added: Compatibility with plugin Free Shipping Label by Devnet.
* Added: New action hook `fc_pro_cart_item_actions_buttons` to add cart item actions that are displayed as buttons.
* Added: New filter hooks to skip loading template files for the cart and cart cross sells features from Fluid Checkout.
* Improved: Compatibility with plugin Extra Product Options & Add-Ons for WooCommerce (by ThemeComplete). Fix missing cart item links to edit cart item options and moved them to the cart items actions section.
* Fixed: Cart item actions styles for action links and action buttons.
* Fixed: Max width for the container element on the cart page when using the plugin's container classes.
* Fixed: Skip loading cart cross-sells template file from Fluid Checkout on other pages other than the cart page.
* Fixed: Do not check for local pickup shipping methods if the feature Local Pickup is not enabled.

= 2.1.9 - 2024-06-20 =

* Bump tested up to WooCommerce 9.0.1
* Added: Compatibility with theme Kenta.
* Added: Compatibility with theme Ettore.
* Added: Compatibility with theme Fennik.
* Added: Compatibility with plugin Ettore Core.
* Fixed: PHP warning message on order details pages.
* Fixed: Layout issues for some elements with class `woocommerce` that are displayed outside the scope of Fluid Checkout.

= 2.1.8 - 2024-06-11 =

* Bump tested up to WordPress 6.5.4 and WooCommerce 8.9.3
* Added: New option to clear selected shipping methods from the pickup location substep, which allows the customer to enter a new shipping address if only pickup locations were previously available and selected.
* Added: Compatibility with theme Kentha.
* Added: Compatibility with theme Go.
* Added: Compatibility with theme Zota.
* Added: Compatibility with theme Beaver Builder Theme.
* Added: Compatibility with theme OnAir2.
* Added: Compatibility with theme SiteOrigin Corp.
* Added: Compatibility with plugin Omniva Shipping.
* Improved: Add support for multiple shipping packages for the Local Pickup feature.
* Improved: Compatibility with theme Blocksy.
* Improved: Compatibility with plugin WooCommerce Local Pickup Plus by SkyVerge. Update pickup location address or hide pickup location section depending on the shipping packages.
* Improved: Compatibility with plugin Elementor PRO. Automatically disable order received page features when using the custom order received page created with Elementor PRO.
* Fixed: Sanitize values set as initial country for the international phone number fields to only accept values available for countries list.
* Fixed: Display local pickup location information on email messages.
* Fixed: Page layout issues when using full site editor (FSE).
* Fixed: Layout of product quantity label on the order summary at checkout for some themes.
* Fixed: Fatal error on compatibility with plugin MyParcel.
* Fixed: Fatal error on account matching feature when trying to check if an account exists but no checkout data is available yet.

= 2.1.7 - 2024-04-25 =

* Bump tested up to WordPress 6.5.2 and WooCommerce 8.8.2
* Added: Compatibility with theme Hub.
* Added: Compatibility with theme Salient.
* Added: Compatibility with theme Savoy.
* Added: Compatibility with theme The Gem.
* Added: Compatibility with plugin WooCommerce Delivery Slots by Iconic.
* Added: Compatibility with plugin MyParcel.
* Fixed: Compatibility with plugin SEUR Oficial. Update map immediately when changing the custom city or postcode field on the shipping method section.
* Fixed: Avoid trying to use cart functions too early before it is ready in some cases, which might result in the cart being emptied unexpectedly.
* Fixed: Translations not being loaded correctly for language variations on WordPress 6.5+.

= 2.1.6 - 2024-03-27 =

* Bump tested up to WooCommerce 8.7.0
* Added: Compatibility with plugin Acowebs Woocommerce Dynamic Pricing by Acowebs.
* Added: Compatibility with plugin Acowebs Woocommerce Dynamic Pricing PRO by Acowebs.
* Added: Compatibility with plugin WebToffee PayPal Express Checkout Payment Gateway for WooCommerce.
* Improved: Compatibility with various themes.
* Improved: Keep checkout page active and show messages when cart is emptied at the checkout page when the feature edit cart items at checkout is enabled.
* Improved: Add delay before triggering update of the cart fragments when the browser tab visibility changes.
* Improved: Compatibility with plugin SEUR Oficial. Use Postcode field instead of State for SEUR 2SHOP local pickup shipping methods.
* Fixed: Missing styles for RTL languages, instead use the main file when the RTL file does not exist.
* Fixed: Spacing around cart page on mobile screens when using the design templates Minimalist and Split.

= 2.1.5 - 2024-03-07 =

* Added: Compatibility with theme Aperitif.
* Added: Compatibility with theme Amphibious.
* Added: Compatibility with plugin Breakdance.
* Improved: Compatibility with plugin SEUR Oficial. Add shipping state and city fields to the SEUR 2Shop shipping method fields when using the Local Pickup feature to remove the shipping address section.
* Improved: Compatibility with plugin Payment Plugins for PayPal WooCommerce. Fix spacing for express checkout buttons on the cart page.
* Fixed: Compatibility with theme Phlox. Cart page elements not clickable because of position for Phlox page background element.
* Fixed: Remove cart item link not displayed on the checkout page when edit cart items on checkout page is enabled but cart page optimizations are disabled.
* Fixed: Convert form field classes to array before trying to merge them to add custom classes.
* Fixed: Do not hide the shipping address section when forcing a single address section for the shipping and billing and a Local Pickup shipping method is selected.

= 2.1.4 - 2024-02-21 =

* Bump tested up to WooCommerce 8.6.1
* Added: Compatibility with theme Kosi.
* Added: Compatibility with theme Pressmart.
* Added: Compatibility with theme BeTheme.
* Added: Compatibility with theme Iona.
* Added: Compatibility with plugin The Bluehost Plugin.
* Added: Compatibility with plugin SEUR Oficial.
* Added: Compatibility with plugin Nets Easy for WooCommerce by Krokedil (a.k.a Dibs Payments).
* Added: Compatibility with plugin Svea Checkout for WooCommerce by The Generation AB.
* Improved: Compatibility with plugin Germanized PRO. Only apply VAT ID compatibility code when that feature is enabled in the Germanized PRO plugin settings.
* Improved: Compatibility with plugin WooCommerce Stripe Gateway. Move hooks to run later, to avoid using resources that are not yet available in some cases.
* Fixed: Cart page contents may not be displayed in some cases.
* Fixed: Shipping state value lost some times when using option to force shipping and billing addresses to be the same.

= 2.1.3 - 2024-02-02 =

* Bump tested up to WordPress 6.4.3 and WooCommerce 8.5.2
* Improved: Add process to automatically generate the installable zip file when creating a new version.
* Fixed: Prevent fatal error when loading order received hooks while preparing to send related emails in some cases.
* Fixed: PHP warning on international phone number feature class.

= 2.1.2 - 2024-01-23 =

* Bump tested up to WooCommerce 8.5.1
* Added: Automatically replace the WooCommerce Cart block with the shortcode-based form.
* Added: Admin notice for when using the Divi Builder cart layout, which is not compatible with Fluid Checkout.
* Added: Compatibility with theme Smart Home.
* Added: Compatibility with theme Cartsy.
* Improved: Compatibility with plugin Colissimo shipping methods for WooCommerce. Set full phone field numbers before phone number format validation from Colissimo is processed.
* Improved: Compatibility with plugin Colissimo shipping methods for WooCommerce. Integration with Local Pickup feature when selecting Colissimo Relay as the shipping method.
* Fixed: Set full phone field numbers before processing checkout form validation.
* Fixed: Only try to apply shortcode wrapper function meant for the order received page when actually on the order received page. Related to the applying grace period for viewing order received details for non-guest customers without logging in.

= 2.1.1 - 2024-01-05 =

* Fixed: File path for PHP Composer autoload file, and update generated PHP composer autoload files.
* Fixed: Moved shortcode wrappers setup to later on the request lifecycle to avoid PHP warnings when some functions of WooCommerce are used early, usually related to cart data initialization.

= 2.1.0 - 2024-01-03 =

* Added: New options of positions to display the billing address, including option to force shipping and billing to the same address.
* Added: Support for block themes using the Full Site Editor (FSE) mode.
* Added: Compatibility with theme BuddyBoss.
* Improved: Compatibility with plugin WooCommerce Stripe Gateway by WooCommerce. Remove the separator section "- OR -" from the checkout page express checkout buttons.
* Fixed: Prevent shipping address section from being unexpectedly closed when updating checkout, only allow these changes when switch between shipping methods involve a `local_pickup` shipping method.
* Removed: Option `fc_pro_enable_cart_page_template` replaced with a filter with the same name, as it makes more sense to have it as such.

= 2.0.7 - 2023-12-14 =

* Bump tested up to WordPress 6.4.2 and WooCommerce 8.4.0
* Added: Compatibility with theme Goya.
* Added: Compatibility with plugin WooCommerce Lottery Pick Number (by wpgenie).
* Fixed: Compatibility with theme Avada. Display cart shipping calculator if it is enabled in the WooCommerce settings.
* Fixed: Compatibility with plugin DPD Baltic Shipping. Save pickup point address from selected pickup terminal and display it on order details pages when using the Local Pickup feature.
* Fixed: Enable pointer events on the cart items remove buttons which might have been disabled by some themes and other plugins.
* Fixed: Remove extra text "Shipping" added by some themes to the shipping costs value column on the order summary on the cart page.

= 2.0.6 - 2023-11-15 =

* Bump tested up to WordPress 6.4.1 and WooCommerce 8.2.2
* Improved: Play `shake` animation on quantity fields when quantity field for that cart item has been reached.
* Fixed: Compatibility with plugin Elementor PRO. Show navigation menus above the order summary on the cart page.
* Removed: Notice about Address Book feature moving to a separate add-on plugin.

= 2.0.5 - 2023-11-10 =

* Added: Compatibility with theme Gizmos.
* Added: Compatibility with theme Botiga.
* Added: Compatibility with plugin Botiga PRO.
* Added: Compatibility with plugin Kadence Shop Kit (WooCommerce extras).
* Added: Compatibility with plugin DPD Baltic Shipping.
* Added: Compatibility with plugin "LP Express" Shipping Method for WooCommerce.
* Added: Compatibility with plugin WPLoyalty.
* Added: Compatibility with plugin WPLoyalty PRO.
* Improved: Added action hooks `fc_pro_cart_item_totals_before` and `fc_pro_cart_item_totals_after` to display custom elements near the cart item total price.
* Improved: Added filter hooks `fc_pro_cart_item_remove_button_label` and `fc_pro_cart_item_remove_button_aria_label` to allow customizing the cart item remove link button label and `aria-label` attribute.
* Fixed: Some functions of the international phone number feature not applying when customer data is needed early.
* Fixed: Apply grace period for viewing order received details for non-guest customers without logging in. This is intended to be a temporary fix until this solution is implemented directly in WooCommerce core as explained here: https://github.com/woocommerce/woocommerce/issues/39750#issuecomment-1783882992
* Fixed: Fatal error on cart page when generating proceed to checkout on WooCommerce versions older than 7.0.

= 2.0.4 - 2023-09-27 =

* Bump tested up to WordPress 6.3.1 and WooCommerce 8.1.1
* Added: Apply highlight background color the order totals row in the order summary on the cart page.
* Added: Compatibility with plugin Dintero Checkout for WooCommerce by Krokedil.
* Added: Compatibility with plugin Deposits & Partial Payments for WooCommerce - Pro by Acowebs.
* Added: Compatibility with plugin Shipping Packages for WooCommerce by OneTeamSoftware.
* Added: Compatibility with plugin Challan - PDF Invoice & Packing Slip for WooCommerce by WebAppick.
* Added: Compatibility with plugin Challan - PDF Invoice & Packing Slip for WooCommerce PRO (Challan Pro) by WebAppick.
* Fixed: Revert shipping address and billing address display order on order details pages and order notification emails to show first billing, then shipping.
* Fixed: Compatibility with plugin TI WooCommerce Wishlist Premium: only display cart item buttons when enabled in the plugin settings.
* Fixed: Losing billing address data when using Local Pickup in some cases.
* Fixed: Do not validate shipping phone fields when a local pickup shipping method is selected.
* Fixed: Styles for the shipping method items with classic and other design templates.
* Fixed: Styles for the latest payment method list items when the payment box is not present, and using any PRO design template.
* Fixed: Do not remove payment method information when email customization option is disabled in the plugin settings.
* Deprecated: Renamed function `FluidCheckout_PRO_CartPage::get_hide_site_header_footer_at_cart`, use `FluidCheckout_PRO_CartPage::is_distraction_free_header_footer_cart` instead.

= 2.0.3 - 2023-09-13 =

* Bump tested up to WooCommerce 8.1
* Added: Compatibility with theme Artemis.
* Added: Compatibility with theme Riode.
* Added: Compatibility with theme XStore.
* Added: Compatibility with plugin TI WooCommerce Wishlist Premium.
* Added: Compatibility with plugin WooCommerce Local Pickup Plus by SkyVerge.
* Fixed: Display elements added to the hook `woocommerce_cart_actions` below the cart items table.
* Fixed: Missing SVG logo when using distraction free cart header.
* Fixed: International phone number validation not working for instant validation (front-end).

= 2.0.2 - 2023-08-24 =

* Bump tested up to WordPress 6.3 and WooCommerce 8.0.2
* Added: Compatibility with theme ZK Nito.
* Added: Compatibility with plugin Hungarian Pickup Points & Shipping Labels for WooCommerce (by Viszt Péter).
* Improved: Compatibility with theme Woodmart. Disable theme checkout options by default.
* Improved: Added `$order` parameter to the filter `fc_pro_order_details_payment_method_hide_section`.
* Improved: Format international phone numbers according to selected country when leaving the field for more consistent experience.
* Fixed: Styles for links in cart items for some edge cases.
* Fixed: Comparison for checkout fields `required` attribute to accept type casting of non-boolean values.
* Fixed: PHP Warning related to gift message options while processing orders with only virtual/digital products.
* Fixed: Padding and RTL styles for international phone number fields.

= 2.0.1 - 2023-08-04 =

* Added: Display pickup location address on the order details pages.
* Improved: Compatibility with theme Woodmart.
* Fixed: Changed the file name for the international phone number flags image to avoid issues with some server configurations causing the flag image to be missing.

= 2.0.0 - 2023-07-18 =

IMPORTANT CHANGE: Address book features has been removed from PRO and moved to a separate plugin.
IMPORTANT CHANGE: Fluid Checkout PRO now requires Fluid Checkout Lite 3.0.0 or newer. All PRO features will be disabled until Fluid Checkout Lite is updated.

* Bump tested up to WooCommerce 7.9
* Changed: Requires Fluid Checkout Lite 3.0.0 or newer.
* Added: New design templates options: Boxed, Split, and Minimalist.
* Improved: Refactor settings to use centralized class with default values.
* Fixed: Shipping calculator and shipping options not showing in the order summary section on cart page in some cases.
* Removed: The address book feature has been removed and is now a separate plugin.

= 1.8.2 - 2023-06-30 =

* Bump tested up to WordPress 6.2.2 and WooCommerce 7.8.1
* Added: Translation to Greek (Greece).
* Added: Compatibility with plugin Extra Product Options & Add-Ons for WooCommerce by ThemeComplete.
* Improved: Compatibility with theme Kadence. Use theme container class when using the theme's header and footer.

= 1.8.1 - 2023-05-31 =

* Added: Compatibility with plugin GP Premium by GeneratePress.
* Added: Compatibility with theme Enfold.
* Fixed: Accessibility label for cart item quantity field and set product image as not focusable on the cart page.
* Fixed: Remove duplicate cart item quantity spinner buttons on cart and checkout pages for many themes.
* Fixed: Scripts not working on order received and view order pages. "Uncaught ReferenceError: fcSettings is not defined".

= 1.8.0 - 2023-05-29 =

* Bump tested up to WooCommerce 7.7.0
* Added: CSS variables for many aspects of the design including: colors, borders, some sizing and spacing aspects.
* Added: Compatibility with theme Electro.
* Added: Compatibility with plugin Oxygen Builder.
* Added: Compatibility with plugin Calculadora de frete melhorada para lojas brasileiras by Luis Bills.
* Improved: Move the account matching message right below the email field.
* Fixed: Account matching not working when registration is required.
* Fixed: PHP warning on quantity input when template is called by other components without the variable `$decimal_places`.
* Fixed: Compatibility with theme Minimog, missing dependencies on cart page breaking functionality.
* Fixed: Missing script dependencies breaking functionality on some themes.

= 1.7.0 - 2023-04-21 =

IMPORTANT CHANGE: Fluid Checkout PRO now requires Fluid Checkout Lite 2.4.0 or newer. All PRO features will be disabled until Fluid Checkout Lite is updated.

* Bump tested up to WooCommerce 7.6.0
* Changed: Requires Fluid Checkout Lite 2.4.0 or newer.
* Added: New widget area for the order received page after the order details.
* Added: Compatibility with plugin Coupon Affiliates - WooCommerce Affiliate Plugin by Elliot Sowersby, RelyWP.
* Improved: Refactored scripts to reduce duplicate code of utility functions and variables.
* Improved: Removed dependency on the library RequireBundle to load scripts and styles.
* Improved: Revert to execute scripts on `load` instead of page `DOMContentLoaded` for better compatibility. Most notably with Cloudflare Rocket Loader.
* Improved: Avoid errors when trying to update cart items via AJAX if other plugins do not correctly handle the filter `woocommerce_update_cart_action_cart_updated`.
* Fixed: Calculation of quantity values when increasing/decreasing quantity using the button spinners for quantity fields with allow decimal values.
* Fixed: Shipping address and shipping method not updating correctly on the checkout page when address is changed from the shipping calculator on the cart page with the Address Book feature enabled.
* Fixed: Pressing ENTER key on coupon code fields was not applying the coupon code.

= 1.6.4 - 2023-04-06 =

* Bump tested up to WordPress 6.2 and WooCommerce 7.5.1
* Improved: Only output `has-fc-cart-ajax` body class when on cart page.
* Fixed: Order summary getting sticky state on mobile when it should not, causing other elements to be overlapped and hidden.
* Fixed: Try to keep shipping address section open only when switching from local pickup shipping methods.

= 1.6.3 - 2023-03-22 =

* Added: Compatibility with plugin "Payment Plugins Braintree For WooCommerce" by Payment Plugins for the Express Checkout feature.
* Added: Compatibility with plugin WooCommerce Quantity Manager by Barn2.
* Improved: Reuse code from the Lite plugin to update shipping address and shipping method from the shipping calculator section on the cart page when using the Address Book feature. Please update Fluid Checkout Lite to version 2.3.3 or later.
* Improved: Show generic error message when an unidentified error happens while trying to update cart items with the Cart Ajax feature.
* Fixed: Local pickup clearing shipping address when selected, causing shipping address to be set as "undefined" and shipping method selection to be lost in some cases.
* Fixed: Prevent Cart Ajax feature from throwing errors when trying to update cart item quantities to the same quantity.

= 1.6.2 - 2023-03-13 =

* Bump tested up to WooCommerce 7.5
* Improved: Add a safe location for translation files at `wp-content/languages/fluid-checkout-pro/`.
* Improved: Support for language variations to use the main language translation. (Ie.: `es_AR` will use `es_ES` for the translation).
* Improved: Compatibility with plugin WooCommerce Order Delivery by Themesquad, updated delivery date template file to version 2.0.0+
* Improved: Add security check to dismiss admin notice links and fix related PHP 8.1 deprecated notices.
* Fixed: PHP warning and errors while trying to update cart items via AJAX calls in some cases.
* Fixed: Multiple issues when trying to customize template files.
* Fixed: Update number-spinner.js library to allow decimal steps on quantity fields when properly configured.

= 1.6.1 - 2023-02-28 =

* Added: Translation to Polish (Poland).
* Added: New filter `fc_pro_order_details_order_status_skip_list` to remove order statuses from the order status bar on the order details pages.
* Added: Compatibility with plugin YITH WooCommerce Uploads Premium.
* Improved: Set order statuses display order for the order status bar.
* Improved: Add distinct class for each order status on the order status progress bar.
* Fixed: Spacing between Payment Plugins PayPal express checkout buttons.
* Fixed: Shipping address section displayed empty in some cases when a local pickup shipping method is selected.
* Fixed: Missing cart header section.
* Fixed: Do not display points and rewards message box when no rewards points will be earned with the purchase.
* Fixed: PHP warnings on order details pages.

= 1.6.0 - 2023-01-27 =

* Bump tested up to WooCommerce 7.4.0
* Added: New feature account matching to associate guest orders with existing customer accounts.
* Added: Compatibility with theme Martfury.
* Added: Compatibility with plugin Klarna Checkout for WooCommerce by Krokedil.
* Added: Compatibility with plugin PaysonCheckout for WooCommerce by Krokedil.
* Improved: Changed the way plugin feature files are registered.
* Removed: Filter `fc_pro_init_features_list` as it has no valid use case.
* Fixed: Wrong redirect to saved addresses list when using the address book feature.

= 1.5.3 - 2023-01-12 =

* Added: Compatibility with theme Razzi.
* Added: Compatibility with theme Qi.
* Added: New filter `fc_pro_cart_button_class_proceed_checkout` to allow customizing the classes of the main "proceed to checkout" button at the cart page.
* Fixed: Spacing for order summary on the cart page on mobile view.

= 1.5.2 - 2023-01-04 =

* Bump tested up to WooCommerce 7.2.2
* Added: Compatibility with theme PeakShops.
* Added: Compatibility with plugin Elementor PRO. Replace the custom cart widget from Elementor PRO with Fluid Checkout cart page optimizations when enabled.
* Fixed: Modal styles not being loaded on all pages that use it.
* Fixed: Show shipping costs on the order summary section at the cart page when using shipping as a separate section.

= 1.5.1 - 2022-12-12 =

* Bump tested up to WooCommerce 7.2.0
* Added: Option to hide cart items errors messages at the checkout page when feature to edit cart items at checkout is enabled, except when submitting checkout for to complete the order.
* Improved: Make cart items errors messages more descriptive and show all errors are once.
* Improved: Compatibility with plugin "Payment Plugins PayPal For WooCommerce" by Payment Plugins, for the Express Checkout feature.
* Improved: Update customized template files with latest changes in WooCommerce 7.2.
* Improved: Execute script on `DOMContentLoaded` instead of page `load` event to enable interactive elements earlier.
* Improved: Set color to quantity field on cart and checkout page so it stands out when a background color is set to the order summary or cart items section.
* Fixed: Spacing for Express Checkout buttons.
* Fixed: Set cart page optimization features default to disabled.
* Fixed: Quantity fields broken on pages other than cart and checkout when using cart page optmization feature.
* Fixed: Only display one message for product "out of stock" or "low stock" when cart item has error.

= 1.5.0 - 2022-12-05 =

* Added: New feature to edit cart items at checkout.
* Added: Compatibility with theme Minimog.
* Added: Compatibility with theme Orchid Store.
* Added: Compatibility with theme Woostify.
* Improved: Compatibility with theme Divi.
* Improved: Changed the layout for cart items on the cart page.
* Improved: Cart item errors are now displayed inside cart items at the cart page, so it is easier for customers to identify and take action to resolve the issues.
* Improved: Refactor use of class `fc-fragment-always-replace` to force replacing cart page fragments.
* Improved: Use filter hook `fc_override_template_with_theme_file` also for template files from Fluid Checkout PRO.
* Improved: Check if template file exists in the override path before trying to use it.
* Removed: Option to enable/disable cart ajax features has been removed, now when the cart page optimizations are enabled, so are the cart ajax features.
* Removed: Filter hook `fc_pro_cart_show_cart_item_subtotal` is no longer necessary as the cart layout now always shows the subtotal.
* Fixed: Do not add payment instructions to order details and emails when order has status `processing`.

= 1.4.5 – 2022-11-21 =

* Bump tested up to WordPress 6.1.1 and WooCommerce 7.1.0
* Added: Compatibility with the upcoming feature WooCommerce HPOS (High Performance Order Storage).
* Added: Compatibility with theme Astra PRO (Astra PRO add-on plugin).
* Added: Compatibility with plugin Woocommerce UPS Israel Domestic Printing Plugin.
* Added: Translation to German Formal (Sie). It is a copy of the German (Germany) translation which is already translated as German Formal (Sie).
* Improved: Use registered gift options fields to save data from the admin order edit screen.
* Fixed: Cart item remove button border styles on some themes.
* Fixed: Do not display message for order awaiting payment when payment method is “Cash on delivery”.
* Fixed: Text “Order payment failed.” not translatable.
* Fixed: Position and spacing of cart items table on newer versions of WooCommerce.
* Fixed: Fatal error when using the Address book feature and Germanized PRO VAT validation.

= 1.4.4 – 2022-10-28 =

* Bump tested up to WordPress 6.0.3 and WooCommerce 7.0.0
* Added: Compatibility with plugin Brazilian Market on WooCommerce.
* Added: Translations for Dutch, Italian, Portuguese Brazil and Spanish.
* Improved: Translations for French and German.
* Improved: Renamed filter fc_pro_shipping_save_checkout_field into fc_pro_address_book_save_checkout_field as it is used both for billing and shipping addresses.
* Improved: Moved address book save checkboxes and address label fields further down on the address forms.
* Fixed: Text “Expand/collapse order updates” not translatable.
* Fixed: Fatal error when using the plugin WooCommerce Shipment Tracking by WooCommerce with the order received page features enabled.

= 1.4.3 – 2022-09-13 =

* Bump tested up to WordPress 6.0.2 and WooCommerce 6.8.2
* Added: Translation to French (France).
* Added: Compatibility with theme Understrap.
* Added: Compatibility with plugin “Stripe For WooCommerce” by Payment Plugins for the Express Checkout feature.
* Added: Compatibility with plugin “PayPal For WooCommerce” by Payment Plugins for the Express Checkout feature.
* Added: New option to display express checkout buttons in one line.
* Improved: Translation to German (Germany).
* Improved: Original text in English US has been professionally revised for grammar mistakes and typos.
* Improved: Compatibility with Checkout Field Editor PRO by Themehigh. Moved compatibility with basic features to Fluid Checkout Lite.
* Improved: Revert changes to Local Pickup feature setting billing address as different from shipping as this code is no longer necessary after implementing a broader solution in the Lite version.
* Fixed: Do not set step as incomplete for international phone number when field is empty.

= 1.4.2 – 2022-08-19 =

* Added: New filter fc_pro_pickup_point_address_data to allow customizing the address displayed as the pickup point.
* Improved: Compatibility with theme Avada.
* Fixed: Layout broken for the delivery date step from the WooCommerce Order Delivery plugin, when delivery date and time fields are used.
* Fixed: Billing address missing values when using Local Pickup feature even when value for the fields provided by the customer.

= 1.4.1 – 2022-08-13 =

* Bump tested up to WooCommerce 6.8
* Added: New option to choose where to display coupon code section on the checkout page.
* Added: New option to choose where to display the redeem points and rewards message from the plugin WooCommerce Points and Rewards by WooCommerce.
* Improved: Compatibility with plugin WooCommerce Amazon Pay. Better integration of Amazon Pay data into the Fluid Checkout sections. Requires Fluid Checkout Lite 2.0.5+
* Improved: Compatibility with plugin Checkout Field Editor for WooCommerce by Themehigh (free version). Custom phone fields now will use international phone number formatting and validation when that feature is enabled.
* Improved: Compatibility with plugin WooCommerce Points and Rewards by WooCommerce.
* Improved: Better performance while loading plugin and theme compatibility classes on websites with a big database. Replaced use of options (from database) with filter hooks.
* Improved: Product quantity column on cart page alignment to right when only products are sold individually.
* Fixed: Use exclusive hooks for the cart order summary section to avoid elements meant for the checkout page from being displayed on the cart page and vice-versa.
* Fixed: Do not use international phone number for all tel fields as they might not be a phone number.
* Fixed: Missing hooks woocommerce_before_cart_totals and woocommerce_after_cart_totals on the cart page.
* Fixed: Fatal error on account address list page when address book is activated.

= 1.4.0 – 2022-08-02 =

* Added: New feature to use international phone number formatting and validation.
* Added: New filter fc_pro_cart_shipping_destination_html to allow customizing the shipping destination text on the cart page.
* Fixed: Add mini cart to cart page fragments and load fragments after loading cart page. Fixes empty mini-cart section on some themes.
* Fixed: PHP Warning from Fluid Checkout after updating any plugin.

= 1.3.4 – 2022-07-22 =

* Bump tested up to WordPress 6.0.1 and WooCommerce 6.7
* Improved: Remove draft order statuses from the order details status bar.
* Fixed: Empty shipping and billing address fields and set default country and state when entering a new address.
* Fixed: Address label fields being persisted after completing an order. The address label will now be cleared for new orders.
* Fixed: Error with Address Book feature after placing an order in some cases.

= 1.3.3 – 2022-07-12 =

* Added: Compatibility with plugin Oxygen.
* Added: Compatibility with theme Woodmart.
* Improved: Compatibility with plugin WooCommerce Amazon Pay.
* Improved: Add text “(optional)” to link button for adding a gift message.

= 1.3.2 – 2022-07-04 =

* Added: New option to choose whether to apply order details layout customizations to the emails.
* Added: New widget area for the cart footer.
* Improved: Apply custom background colors for the cart page, header and footer to match the settings from the checkout page.
* Improved: Clarify “Caution” notice for the address book migration tool.
* Fixed: Spacing around cart widgets.
* Fixed: Spacing for cart items columns.
* Fixed: Detect changes to quantity fields on cart when theme does not trigger the change event as expected.
* Fixed: Fatal error on PHP versions older than 7.4 when order received feature is enabled.

= 1.3.1 – 2022-06-29 =

* Fixed: Empty line before order received class could cause issues in other plugins or cause error depending on PHP settings.

= 1.3.0 – 2022-06-27 =

* Bump tested up to WordPress 6.0 and WooCommerce 6.6.1
* Added: New feature Cart Page layout optimizations.
* Added: New feature Order Received layout optimizations.
* Added: Compatibility with plugin WooCommerce Subscriptions.
* Added: Compatibility with plugin License Manager for WooCommerce.
* Improved: Detect if Fluid Checkout (Lite) is already installed and show an activation link on the required plugin notice.
* Improved: Clear object cache with wp_cache_flush when saving settings or updating the plugin.
* Improved: Removed the “Advanced” settings tab, re-organized the checkout settings.
* Improved: Spacing around trust symbols widget areas.
* Improved: Renamed template file order-details-gift-options.php to order-details-gift-message.php.
* Fixed: Not being able to save addresses to the address book when state field is not required for the country.

= 1.2.5 – 2022-05-20 =

* Fixed: Fix hook used to output the new shipping address form when address book is enabled.

= 1.2.4 – 2022-05-20 =

* Fixed: Use new hooks fc_checkout_before_step_shipping_fields_inside and fc_checkout_after_step_shipping_fields_inside introduced in Fluid Checkout (free) 1.5.8 for outputing the address book elements.

= 1.2.3 – 2022-03-04 =

* Fixed: Only change checked state for “billing same as shipping” from Address Book when customer has at least one saved address.
* Fixed: Restore previous values entered to new addresses when switching between address sources.
* Fixed: Only apply checkout fields changes for new address “save” and “label” fields when adding those fields.

= 1.2.2 – 2022-02-07 =

* Fixed: Conditional fields not working in some sections – compatibility with Checkout Field Editor for WooCommerce (PRO).
* Fixed: Prevent fatal errors when using the Plugin Organizer or similar plugins. Also check if the class FluidCheckout from the lite version is available before loading the PRO version features.

= 1.2.1 – 2022-02-05 =

* Fixed: Order of fields at checkout page not matching the order set via the plugin Checkout Field Editor for WooCommerce (PRO) – by ThemeHigh.

= 1.2.0 – 2022-02-05 = (first public release)

* Added: New feature Address Book.
* Added: Compatibility with plugin Checkout Field Editor for WooCommerce (PRO) – by ThemeHigh.
* Added: Compatibility with plugin WooCommerce Order Delivery – by Themesquad.
* Added: Compatibility with plugin WooCommerce Points and Rewards – by WooCommerce.
