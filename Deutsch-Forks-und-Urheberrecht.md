# Forks und Urheberrecht

`autoDoIt` ist ein öffentlich einsehbares, **source-available** Projekt von
**ame824**. Die vollständigen Bedingungen stehen in
[`LICENSE.md`](https://github.com/ame824/autoDoIt/blob/main/LICENSE.md), der
kurze Urheberhinweis in
[`NOTICE.md`](https://github.com/ame824/autoDoIt/blob/main/NOTICE.md).

## Was ausdrücklich erlaubt ist

Ein öffentlicher GitHub-Fork für die persönliche Bitburner-Konfiguration ist
willkommen. Dazu gehören insbesondere Änderungen in `core/config.js` und das
Umstellen des Updaters auf den eigenen Fork. Ebenfalls erlaubt sind Forks, in
denen Änderungen für einen späteren Beitrag zum Original vorbereitet werden.

Dabei müssen Copyright, Credits, Lizenz, NOTICE, der Link zu
`ame824/autoDoIt` und ein sichtbarer Fork-/Änderungshinweis erhalten bleiben.

## Was nicht erlaubt ist

- autoDoIt oder wesentliche Teile als eigene Originalentwicklung ausgeben;
- Copyright, Credits oder Herkunft entfernen oder verschleiern;
- eine veränderte Fassung als offizielles autoDoIt-Release darstellen;
- größere Ableitungen außerhalb der in der Lizenz genannten Ausnahmen ohne
  vorherige Erlaubnis veröffentlichen oder kommerziell verwenden.

## Automatische Fork-Prüfung

Eine tägliche GitHub Action betrachtet das Fork-Netzwerk. Unveränderte und
reine `core/config.js`-Forks mit vollständiger Attribution gelten als erlaubt.
Fehlt die erkennbare Namensnennung oder der Upstream-Link, wird ein interner
Prüfhinweis erzeugt. Änderungen außerhalb der Konfiguration werden nur als
**manuell zu prüfen** markiert.

Der Workflow wurde nach der Einrichtung live gestartet und erfolgreich gegen
das reale Fork-Netzwerk geprüft.

Der Monitor beschuldigt oder meldet niemanden automatisch. Ein Fund wird erst
von einem Menschen geprüft. Bei einem echten Problem folgt zunächst eine
freundliche Kontaktaufnahme; weitere Schritte kommen nur bei einer bestätigten
Verletzung in Betracht.

## Aktueller Stand

Die derzeit bekannten Forks sind unproblematisch: Einer ist unverändert, der
andere ändert nur die persönliche Konfiguration und lässt Attribution sowie
Upstream-Link bestehen.

[English version](English-Forks-and-Attribution)
