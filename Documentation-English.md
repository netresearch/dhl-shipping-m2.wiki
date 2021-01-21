# Post & DHL Shipping for Magento 2

The _Post & DHL Shipping_ extension for Magento 2 enables merchants to use different shipping services for order fulfillment:

- Book shipment labels with DHL Parcel Germany
- Book return shipment labels with DHL Parcel Germany
- Book stamps with Deutsche Post Internetmarke
- Auto-complete addresses with Deutsche Post Direkt Datafactory AUTOCOMPLETE
- Validate shipping addresses with Deutsche Post Direkt ADDRESSFACTORY

## Installation

The _Post & DHL Shipping_ extension for Magento 2 consists of multiple Composer packages. As an integrator, you acquire the [Composer metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` from the [Magento Marketplace](https://marketplace.magento.com/dhl-shipping-m2.html) which defines the composition of required packages. Proceed with the [installation via Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) or follow the [command line installation procedure](https://devdocs.magento.com/extensions/install/).

The Deutsche Post modules are included with the metapackage for comvenience. If you do not plan to use them, it is advised to uninstall them from your project.

## Usage

The functionality of the _Post & DHL Shipping_ extension for Magento 2 is provided through multiple Composer packages.

Individual shipping services are documented on their respective Wiki pages on GitHub:

- [DHL Paket, DHL Paket Returns, Deutsche Post Internetmarke](https://github.com/netresearch/dhl-module-carrier-paket/wiki/Documentation-English)
- [Deutsche Post Direkt ADDRESSFACTORY](https://github.com/netresearch/deutschepost-module-addressfactory-m2/wiki/Documentation-English)
- [Deutsche Post Direkt Datafactory AUTOCOMPLETE](https://github.com/netresearch/deutschepost-module-autocomplete-m2/wiki/Documentation-English)

> The version numbers displayed in the module configuration belong to the individual composer packages and are not the same as the metapackage version number displayed on the Magento Marketplace.

## System Requirements and Uninstallation

You can find detailed system requirements and uninstallation instructions in the README files of the packages:

- [DHL Parcel Germany](https://github.com/netresearch/dhl-module-carrier-paket/blob/master/README.md)
- [DHL Parcel Germany Returns](https://github.com/netresearch/dhl-module-carrier-paket-returns/blob/master/README.md)
- [Deutsche Post Direkt ADDRESSFACTORY](https://github.com/netresearch/deutschepost-module-addressfactory-m2/blob/master/README.md)
- [Deutsche Post Direkt Datafactory AUTOCOMPLETE](https://github.com/netresearch/deutschepost-module-autocomplete-m2/blob/master/README.md)

To remove the DHL Shipping metapackage from your system after uninstallation of the individual packages, run the following command from your Magento 2 root directory:

     composer remove dhl/shipping-m2

## Technical Support

In case of questions or problems, please have a look at the Support Portal
(FAQ) first: https://dhl.support.netresearch.de

If the problem cannot be resolved, you can contact the support team via the
Support Portal or by sending an email to <dhl.support@netresearch.de>
