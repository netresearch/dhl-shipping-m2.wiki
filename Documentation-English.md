# DHL Shipping for Magento® 2

The DHL Shipping extension for Magento® 2 enables merchants to fulfill shipments with DHL shipping methods across multiple divisions.

## Included DHL Shipping Methods

The following DHL shipping methods are currently included:

- DHL Paket
- DHL Paket Returns

## Installation

The DHL Shipping extension for Magento® 2 consists of multiple packages. As an integrator, you acquire the [Composer metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-solutions` from the [Magento® Marketplace](https://marketplace.magento.com/dhl-shipping-m2.html) which defines the composition of required packages. Proceed with the [installation via Magento® Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) or follow the [command line installation procedure](https://devdocs.magento.com/extensions/install/).

## Usage

The DHL Shipping extension for Magento® 2 consists of separate packages for each supported DHL shipping method.

You can find documentation for the separate carrier packages on their respective Wiki pages on GitHub:

- [DHL Paket & Paket Returns Wiki](https://github.com/netresearch/dhl-module-carrier-paket/wiki)

## System Requirements and Uninstallation

You can find detailed system requirements and uninstallation instructions in the README files of the carrier packages:

- [DHL Paket README](https://github.com/netresearch/dhl-module-carrier-paket)
- [DHL Paket Returns README](https://github.com/netresearch/dhl-module-carrier-paket-returns)

To remove the DHL Shipping meta package from your system, run the following command from your Magento® 2 root directory:

     composer remove dhl/shipping-m2

## Technical Support

In case of questions or problems, please have a look at the Support Portal
(FAQ) first: https://dhl.support.netresearch.de

If the problem cannot be resolved, you can contact the support team via the
Support Portal or by sending an email to <dhl.support@netresearch.de>
