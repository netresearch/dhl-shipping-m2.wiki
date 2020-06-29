# DHL Shipping für Magento 2

Mit der Extension DHL Shipping für Magento 2 können Händler verschiedene Versanddienstleistungen für die Verarbeitung ihrer Sendungen nutzen.

Aktuell enthalten sind:

- DHL Paket
- DHL Paket Retoure

## Installation

Die DHL Shipping-Extension für Magento 2 besteht aus mehreren Composer Packages. Als Integrator erhalten Sie das [Composer-Metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` vom [Magento Marketplace](https://marketplace.magento.com/dhl-shipping-m2.html), das die Zusammensetzung der erforderlichen Packages definiert. Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).

## Verwendung

Die Funktionalität der DHL Shipping-Extension für Magento 2 wird durch mehrere Composer-Packages bereitgestellt.

Einzelne Versanddienstleistungen sind in dem jeweiligen Wiki auf GitHub dokumentiert:

- [DHL Paket & Paket Retoure Wiki](https://github.com/netresearch/dhl-module-carrier-paket/wiki)

> Die Versionsnummern, die in der Modulkonfiguration angezeigt werden, gehören zu den jeweiligen Composer-Paketen und sind nicht unbedingt identisch mit der Versionsnummer, die im Magento Marketplace angezeigt wird.

## Systemanforderungen und Deinstallation

Sie finden detaillierte Systemanforderungen und Anleitungen zur Deinstallation in den README-Dateien der einzelnen Packages:

- [DHL Paket](https://github.com/netresearch/dhl-module-carrier-paket/blob/master/README.md)
- [DHL Paket Returns](https://github.com/netresearch/dhl-module-carrier-paket-returns/blob/master/README.md)

Um anschließend das *DHL Shipping* Metapackage aus Ihrem System zu entfernen, führen Sie den folgenden Befehl in Ihrem Magento 2 Basisverzeichnis aus:

     composer remove dhl/shipping-m2

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://dhl.support.netresearch.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per E-Mail unter <dhl.support@netresearch.de> kontaktieren.
