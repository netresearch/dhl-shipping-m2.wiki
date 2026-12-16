# Post & DHL Shipping for Magento 2

The _Post & DHL Shipping_ extension for Magento 2 enables merchants to use different shipping services for order fulfillment:

- Book shipment labels with DHL Parcel Germany
- Book return shipment labels with DHL Parcel Germany
- Book stamps with Deutsche Post Internetmarke

## Installation

The _Post & DHL Shipping_ extension for Magento 2 consists of multiple Composer packages. As an integrator, you acquire the [Composer metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` from the [Adobe Commerce Marketplace](https://commercemarketplace.adobe.com/dhl-shipping-m2.html) which defines the composition of required packages. Install it with Composer as described in [Manage third-party extensions](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/extensions).

The Deutsche Post Internetmarke module is included with the metapackage for convenience. If you do not plan to use it, it is advised to uninstall it from your project.

## Usage

The functionality of the _Post & DHL Shipping_ extension for Magento 2 is provided through multiple Composer packages.

Individual shipping services are documented on their respective Wiki pages on GitHub:

- [DHL Paket, DHL Paket Returns, Deutsche Post Internetmarke](https://github.com/lufox-digital/dhl-module-carrier-paket/wiki/Documentation-English)

> The version numbers displayed in the module configuration belong to the individual composer packages and are not the same as the metapackage version number displayed on the Adobe Commerce Marketplace.

## System Requirements and Uninstallation

The extension requires PHP 8.3, 8.4 or 8.5 and Magento Open Source or Adobe Commerce 2.4.8 or 2.4.9.

You can find detailed system requirements and uninstallation instructions in the README files of the packages:

- [DHL Parcel Germany](https://github.com/lufox-digital/dhl-module-carrier-paket/blob/main/README.md)
- [DHL Parcel Germany Returns](https://github.com/lufox-digital/dhl-module-carrier-paket-returns/blob/main/README.md)
- [Deutsche Post Internetmarke](https://github.com/lufox-digital/deutschepost-module-internetmarke/blob/main/README.md)

To remove the DHL Shipping metapackage from your system after uninstallation of the individual packages, run the following command from your Magento 2 root directory:

     composer remove dhl/shipping-m2

## Technical Support

In case of questions or problems, please have a look at the Support Portal
(FAQ) first: https://dhl.support.lufox.de

If the problem cannot be resolved, you can contact the support team via the
Support Portal or by sending an email to <dhl.support@lufox.de>
