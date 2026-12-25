# Methodik

## Was gezählt wird

Repertwave besucht öffentlich erreichbare Webseiten von Betrieben und Organisationen in Deutschland, vor allem unter .de. Je Webseite werden höchstens wenige Seiten gelesen (Startseite, Kontakt, Impressum, bei Bedarf eine Shop- oder Termin-Seite). Wir halten uns an robots.txt.

Aus dem Quelltext erkennen wir Technik (Content-System, Shop-System, Plugins, Dienste), aus den DNS-Einträgen den Hoster. Merkmale wie „Handy-Version“ oder „Online-Buchung“ entstehen aus festen Regeln.

## Wie gezählt wird

- **Einheit:** eine Webseite. Dieselbe Webseite unter mehreren Domains zählt einmal.
- **Grundgesamtheit:** alle ausgewerteten Webseiten am Stichtag (Dezember 2026: 4.760.979).
- **Bundesland:** aus der Postleitzahl im Impressum. Webseiten ohne erkannte PLZ fehlen in den Länder-Werten, zählen aber bundesweit.
- **Branchengruppe:** aus Inhalt und Titel der Webseite. Webseiten ohne erkannte Branche fehlen in den Branchen-Werten. Vereine und Behörden sind dort ausgelassen.
- **Untergrenze:** Werte unter 20 Webseiten werden nie gespeichert und nie veröffentlicht.
- **Index:** Anteil in einem Bundesland geteilt durch den Anteil bundesweit. 2,0 heißt doppelt so häufig wie im Schnitt. Gewertet nur ab 100 Webseiten im Land.
- **Shops ohne Updates:** Shopware 5 (Wartung endete Juli 2024), Magento 1 (Support endete Juni 2020) und osCommerce. Der Anteil bezieht sich auf alle erkannten Shop-Systeme.
- **Hoster:** ohne vorgeschaltete Dienste wie Cloudflare, Fastly oder Akamai und ohne Parkseiten-Anbieter. Der eigentliche Hoster dahinter ist dort unbekannt.

## Grenzen

- Erkannt wird nur, was im Quelltext oder in DNS sichtbar ist. Fehlt ein Merkmal, heißt das „nicht erkannt“, nicht sicher „nicht vorhanden“.
- Nicht erreichbare oder durch robots.txt gesperrte Webseiten fehlen.
- Die Auswertung läuft laufend. Neue Erkennungsregeln können Werte zwischen zwei Monaten verschieben. Solche Änderungen stehen im [CHANGELOG](CHANGELOG.md).
- Es sind Zählungen, keine Hochrechnungen und keine Schätzungen.

## Datenschutz

Veröffentlicht werden nur Summen. Keine Domains, keine Firmennamen, keine Orte unterhalb der Bundesland-Ebene, keine Werte unter 20.

## Datenquellen

- Webseiten: eigene Abrufe von repertwave.de
- Domain-Listen unter anderem aus [Common Crawl](https://commoncrawl.org), [OpenStreetMap](https://www.openstreetmap.org/copyright) (© OpenStreetMap-Mitwirkende, ODbL) und [Overture Maps](https://overturemaps.org) (CDLA-Permissive-2.0)
- Postleitzahlen: [GeoNames](https://www.geonames.org) (CC BY 4.0)
- Ländergrenzen der Karte: [Natural Earth](https://www.naturalearthdata.com) (gemeinfrei)
