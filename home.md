The extension *DHL Global Web Services* (DHLGW) is a plugin to integrate DHL logistics APIs into the Magento 2 platform's order processing workflow. The core features of the extension are:

* Display shipping rates in checkout
* Offer value-added shipping services in checkout
* Retrieve shipping documentation (primarily the shipping label) manually via admin panel
* Automate shipping documentation retrieval
* Display parcel tracking information in customer account and admin panel

The extension is designed to connect to the web services of multiple DHL divisions (e.g. DHL Paket, DHL Express, DHL eCommerce). In order to support multi-carrier capabilities, the extension is composed of several packages:

* API SDKs (PHP libraries): encapsulate access to the DHL web services
* Carriers (Magento modules): consume the Magento platform's shipping-related interfaces, apply DHL business logic, pass service requests to API SDKs
* Shipping Core (Magento module): provide general, carrier-agnostic functionality, shared to and consumed by the carrier modules
* UI (Magento module): display the shipping core's features in the Magento frontend and admin panel

### Technical Documentation

A technical overview can be found in the [DHL Shipping Core Wiki](https://git.netresearch.de/dhl/global-web-services/module-shipping-core/wikis/home).

### Installation

As long as the extension is not officially published on Magento Marketplace or Packagist, perform the following steps to install all required packages:

1. Allow installation of development packages
1. Add repositories to the root `composer.json`
1. Require the metapackage

```json
{
    "minimum-stability": "dev",
    "prefer-stable": true,
    "repositories": [
        {
            "type": "composer",
            "url": "https://repo.magento.com/"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/global-web-services.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-bcs.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-bcs-returns.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-location-finder.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-parcel-management.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-ecom-authentication.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-ecom-label-v1.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-ecom-product-finder.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-express.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/sdk-api-unified-tracking.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-shipping-core.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-ui.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-carrier-paket.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-carrier-paket-returns.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-carrier-ecommerce.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-carrier-express.git"
        },
        {
            "type": "vcs",
            "url": "git@git.netresearch.de:dhl/global-web-services/module-unified-tracking.git"
        }
    ]
}
```

```
composer require dhl/global-web-services:^0.5.0
```
