# Post & DHL Shipping für Magento 2

Mit der Extension _Post & DHL Shipping_ für Magento 2 können Händler verschiedene Versanddienstleistungen für die Verarbeitung ihrer Sendungen nutzen:

- Versandetiketten buchen über DHL Paket
- Retourenetiketten buchen über DHL Paket
- Briefmarken buchen über Deutsche Post Internetmarke

## Installation

Die Extension _Post & DHL Shipping_ für Magento 2 besteht aus mehreren Composer Packages. Als Integrator erhalten Sie das [Composer-Metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` vom [Adobe Commerce Marketplace](https://commercemarketplace.adobe.com/dhl-shipping-m2.html), das die Zusammensetzung der erforderlichen Packages definiert. Installieren Sie es mit Composer, wie unter [Manage third-party extensions](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/extensions) beschrieben.

Das Modul Deutsche Post Internetmarke ist im Metapackage enthalten und ergänzt die DHL-Module. Wenn Sie es nicht nutzen, empfiehlt es sich, das Modul aus Ihrem Projekt zu entfernen.

## Verwendung

Die Funktionalität der Extension _Post & DHL Shipping_ für Magento 2 wird durch mehrere Composer-Packages bereitgestellt.

Einzelne Versanddienstleistungen sind in dem jeweiligen Wiki auf GitHub dokumentiert:

- [DHL Paket, DHL Paket Retoure, Deutsche Post Internetmarke](https://github.com/lufox-digital/dhl-module-carrier-paket/wiki/Documentation-German)

> Die Versionsnummern, die in der Modulkonfiguration angezeigt werden, gehören zu den jeweiligen Composer-Paketen und sind nicht unbedingt identisch mit der Versionsnummer, die im Adobe Commerce Marketplace für das Metapackage angezeigt wird.

## Systemanforderungen und Deinstallation

Die Extension setzt PHP 8.3, 8.4 oder 8.5 und Magento Open Source bzw. Adobe Commerce 2.4.8 oder 2.4.9 voraus.

Sie finden detaillierte Systemanforderungen und Anleitungen zur Deinstallation in den README-Dateien der einzelnen Packages:

- [DHL Paket](https://github.com/lufox-digital/dhl-module-carrier-paket/blob/main/README.md)
- [DHL Paket Returns](https://github.com/lufox-digital/dhl-module-carrier-paket-returns/blob/main/README.md)
- [Deutsche Post Internetmarke](https://github.com/lufox-digital/deutschepost-module-internetmarke/blob/main/README.md)

Um anschließend das *DHL Shipping* Metapackage aus Ihrem System zu entfernen, führen Sie den folgenden Befehl in Ihrem Magento 2 Basisverzeichnis aus:

     composer remove dhl/shipping-m2

## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://dhl.support.lufox.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per E-Mail unter <dhl.support@lufox.de> kontaktieren.
