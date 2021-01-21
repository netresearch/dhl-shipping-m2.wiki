# Post & DHL Shipping für Magento 2

Mit der Extension _Post & DHL Shipping_ für Magento 2 können Händler verschiedene Versanddienstleistungen für die Verarbeitung ihrer Sendungen nutzen:

- Versandetiketten buchen über DHL Paket
- Retourenetiketten buchen über DHL Paket
- Briefmarken buchen über Deutsche Post Internetmarke
- Adressen vervollständigen mit Deutsche Post Direkt Datafactory AUTOCOMPLETE
- Adressprüfung und -korrektur durchführen mit Deutsche Post Direkt ADDRESSFACTORY

## Installation

Die Extension _Post & DHL Shipping_ für Magento 2 besteht aus mehreren Composer Packages. Als Integrator erhalten Sie das [Composer-Metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` vom [Magento Marketplace](https://marketplace.magento.com/dhl-shipping-m2.html), das die Zusammensetzung der erforderlichen Packages definiert. Fahren Sie mit der [Installation über den Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) fort oder nutzen Sie die [Befehlszeilen-Installationsprozedur](https://devdocs.magento.com/extensions/install/).

Die Module der Deutschen Post komplementieren die DHL-Kernmodule. Sollten Sie diese nicht verwenden, dann wird empfohlen, sie aus Ihrem Projekt zu entfernen.

## Verwendung

Die Funktionalität der Extension _Post & DHL Shipping_ für Magento 2 wird durch mehrere Composer-Packages bereitgestellt.

Einzelne Versanddienstleistungen sind in dem jeweiligen Wiki auf GitHub dokumentiert:

- [DHL Paket, DHL Paket Retoure, Deutsche Post Internetmarke](https://github.com/netresearch/dhl-module-carrier-paket/wiki)
- [Deutsche Post Direkt ADDRESSFACTORY](https://github.com/netresearch/deutschepost-module-addressfactory-m2/wiki/Documentation-German)
- [Deutsche Post Direkt Datafactory AUTOCOMPLETE](https://github.com/netresearch/deutschepost-module-autocomplete-m2/wiki/Documentation-German)

> Die Versionsnummern, die in der Modulkonfiguration angezeigt werden, gehören zu den jeweiligen Composer-Paketen und sind nicht unbedingt identisch mit der Versionsnummer, die im Magento Marketplace für das Metapackage angezeigt wird.

## Systemanforderungen und Deinstallation

Sie finden detaillierte Systemanforderungen und Anleitungen zur Deinstallation in den README-Dateien der einzelnen Packages:

- [DHL Paket](https://github.com/netresearch/dhl-module-carrier-paket/blob/master/README.md)
- [DHL Paket Returns](https://github.com/netresearch/dhl-module-carrier-paket-returns/blob/master/README.md)
- [Deutsche Post Direkt ADDRESSFACTORY](https://github.com/netresearch/deutschepost-module-addressfactory-m2/blob/master/README.md)
- [Deutsche Post Direkt Datafactory AUTOCOMPLETE](https://github.com/netresearch/deutschepost-module-autocomplete-m2/blob/master/README.md)

Um anschließend das *DHL Shipping* Metapackage aus Ihrem System zu entfernen, führen Sie den folgenden Befehl in Ihrem Magento 2 Basisverzeichnis aus:

     composer remove dhl/shipping-m2

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://dhl.support.netresearch.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per E-Mail unter <dhl.support@netresearch.de> kontaktieren.
