Project Wiki: Disable Custom Payment Gateway for Specific WooCommerce Products

Overview

This functionality allows you to disable a custom payment gateway for specific WooCommerce products. It provides control over the payment methods available for certain products during checkout, ensuring that only the allowed gateways are displayed for restricted items.


---

Features

Custom Gateway Restriction: Disable specific payment gateways for particular products.

Easy Configuration: Set product IDs to apply restrictions and configure which gateway to disable.

WooCommerce Integration: Seamlessly integrates with WooCommerce’s payment gateway system.



---

Installation Guide

Step 1: Install the Plugin

1. Download the Plugin: Obtain the .zip file for the plugin.


2. Upload the Plugin to WordPress:

Log in to your WordPress admin dashboard.

Navigate to Plugins > Add New.

Click on Upload Plugin.

Choose the downloaded .zip file and click Install Now.




Step 2: Activate the Plugin

1. After installation, click Activate to enable the plugin.


2. The plugin will now be active and ready for configuration.




---

Configuration

Step 1: Configure the Payment Gateway Restrictions

1. After activation, navigate to WooCommerce > Settings in your WordPress dashboard.


2. Go to the Payment Gateways section, where you’ll see the configuration options for this functionality.


3. Enter Product IDs:

In the settings, you’ll find an option to input the product IDs for which the payment gateway should be disabled.

Add the product IDs (separated by commas) of the restricted products.



4. Select Payment Gateway to Disable:

Choose the specific custom payment gateway you want to disable for those products from the available options.



5. Save Changes: After configuring, click Save Changes to apply the settings.



Step 2: Customize for Specific Products

Add the product IDs for the specific products you want to restrict the gateway for.

Configure the payment gateway ID that needs to be disabled.



---

Testing the Configuration

1. Add Restricted Products to Cart: Go to the front end of your store and add a restricted product to the cart.


2. Proceed to Checkout: Go to the checkout page and verify that the selected payment gateway is no longer available for checkout with the restricted product.


3. Confirm Gateway Restriction: For non-restricted products, the payment gateway should still be available.




---

Troubleshooting

Payment Gateway Not Disabling: Ensure that the correct product IDs and gateway ID are configured. Double-check that you are entering the product IDs accurately in the settings.

Issues on Checkout: If the plugin doesn’t seem to apply the restriction, clear your browser cache and try again. Ensure that no conflicts exist with other payment gateway plugins.



---

FAQs

1. How do I find the product ID for a WooCommerce product?

Navigate to Products in the WordPress dashboard, edit the product, and you will find the product ID in the URL (e.g., post=123 means the product ID is 123).


2. Can I restrict more than one payment gateway?

No, this version only allows disabling one specific payment gateway per configuration. Future updates may support additional restrictions.



---

Support

For assistance or further questions, please contact the support team at Akshay Pratap Upadhyay.


---

Changelog

Version 1.0

Initial release of the plugin, enabling payment gateway restrictions for specific WooCommerce products.