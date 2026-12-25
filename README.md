# Webseiten-Statistik Deutschland

Was auf den Webseiten deutscher Betriebe läuft. Gezählt, nicht geschätzt.

Wir besuchen Webseiten von Betrieben in Deutschland und werten aus, welche Technik dort läuft und was fehlt. Hier veröffentlichen wir jeden Monat die Summen daraus, als Grafiken zum Ansehen und als CSV zum Weiterrechnen.

**Stand Dezember 2026:** 4.760.979 ausgewertete Webseiten.

---

## Jedes System hat sein Lieblings-Bundesland

![Jedes System hat sein Lieblings-Bundesland](https://cdn.jsdelivr.net/gh/repertwave/webseiten-statistik@main/grafiken/2026-12/heimvorteil.png)

Squarespace und Drupal sind in Berlin rund dreimal so häufig wie im Bundesschnitt. Webflow und Wix sind in Hamburg zu Hause, Joomla in Thüringen, Jimdo und TYPO3 in Schleswig-Holstein. Wer Kunden für ein bestimmtes System sucht, findet sie nicht überall gleich dicht.

## Wo Online-Shops auf Software ohne Updates laufen

![Wo Online-Shops auf Software ohne Updates laufen](https://cdn.jsdelivr.net/gh/repertwave/webseiten-statistik@main/grafiken/2026-12/shops_ohne_updates.png)

9.329 Shops laufen noch auf Shopware 5 oder Magento 1. Für beide gibt es keine Sicherheits-Updates mehr. Das sind 3 % aller erkannten Shop-Systeme, in Sachsen und Niedersachsen fast 5 %.

## Wo KI-Chats und KI-Telefone schon angekommen sind

![Wo KI-Chats und KI-Telefone schon angekommen sind](https://cdn.jsdelivr.net/gh/repertwave/webseiten-statistik@main/grafiken/2026-12/ki_je_branche.png)

Erst 0,2 % aller Webseiten haben einen KI-Assistenten. Vorne liegen Hotels und, etwas überraschend, das Handwerk. Dort zählen auch KI-Telefone, die Anrufe annehmen. Friseure und Kosmetik buchen dagegen schon zu 12,5 % online, nutzen aber kaum KI.

## Welche Branchen am Handy abgehängt sind

![Welche Branchen am Handy abgehängt sind](https://cdn.jsdelivr.net/gh/repertwave/webseiten-statistik@main/grafiken/2026-12/ohne_handy_je_branche.png)

Bei Hotels und Pensionen hat jede fünfte Webseite keine erkannte Handy-Version. Auch Kanzleien und Spediteure liegen weit vorne.

## Womit deutsche Webseiten gebaut sind

![Womit deutsche Webseiten gebaut sind](https://cdn.jsdelivr.net/gh/repertwave/webseiten-statistik@main/grafiken/2026-12/cms.png)

WordPress läuft auf fast jeder dritten Webseite. Danach kommt lange nichts. Die Baukästen der Hoster (IONOS, STRATO) sind zusammen größer als TYPO3.

---

## Die Daten

Alle Dateien liegen in [`daten/2026-12/`](daten/2026-12/), UTF-8, Komma als Trennzeichen, Punkt als Dezimalzeichen.

| Datei | Inhalt |
|---|---|
| `cms.csv` | Content-Systeme und Baukästen, Anzahl und Anteil |
| `cms_heimvorteil.csv` | Stärkstes Bundesland je System, mit Index gegenüber dem Bundesschnitt |
| `hoster.csv` | Die zehn größten Hoster |
| `shops_ohne_updates.csv` | Shops auf Systemen ohne Hersteller-Updates |
| `shops_ohne_updates_je_land.csv` | Dasselbe je Bundesland |
| `branchen.csv` | Je Branchengruppe: KI-Assistent, Chat, Online-Buchung, ohne Handy-Version, ohne HTTPS |

Wie wir zählen und wo die Grenzen liegen, steht in [METHODIK.md](METHODIK.md).

## Nutzung

Die Daten stehen unter [CC BY 4.0](LICENSE). Du darfst sie frei nutzen, auch kommerziell, in Artikeln, Vorträgen und eigenen Auswertungen. Bitte nenne die Quelle so:

> Quelle: Repertwave Webseiten-Statistik, repertwave.de, Stand Dezember 2026, CC BY 4.0

Fragen oder Ideen für weitere Auswertungen? Schreib uns über [repertwave.de](https://repertwave.de).

Alle genannten Marken gehören ihren Inhabern. Es besteht keine Partnerschaft mit den genannten Anbietern.
