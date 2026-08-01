# Installation

## Normale Installation

Diese Variante ist der bequeme Standard. Im Bitburner-Terminal:

```text
wget https://raw.githubusercontent.com/ame824/autoDoIt/main/git-pull.js git-pull.js
run git-pull.js --start
```

`git-pull.js` lädt das Laufzeitmanifest und alle benötigten Dateien. `--start`
führt den Selbsttest aus und startet danach `autoDoIt.js`.

### Spätere manuelle Aktualisierung

```text
run git-pull.js
```

Wenn autoDoIt bereits läuft, stoppt der Updater den Scheduler kontrolliert,
ersetzt die Dateien, prüft sie und startet ihn mit den bisherigen Argumenten
neu.

### Nützliche Updater-Optionen

```text
run git-pull.js --branch main
run git-pull.js --repo ame824/autoDoIt --start
run git-pull.js --skip-test
```

## Starter-Installation unter 16 GiB

Der vollständige Updater kann auf einem sehr kleinen Home-Server zu viel RAM
benötigen. Dafür gibt es `git-pull-lite.js`:

```text
wget https://raw.githubusercontent.com/ame824/autoDoIt/main/git-pull-lite.js git-pull-lite.js
run git-pull-lite.js
run autoDoIt.js
```

Der Lite-Updater benötigt ungefähr 2,7 GiB, lädt aber dasselbe vollständige
System. Um unter 4 GiB zu bleiben, startet er weder Selbsttest noch Scheduler
automatisch.

## Startoptionen

```text
run autoDoIt.js
run autoDoIt.js --once
run autoDoIt.js --no-ui
run autoDoIt.js --lang de
run autoDoIt.js --lang en
run autoDoIt.js --agree-exploit-risk
run autoDoIt.js --darknet-console
run autoDoIt.js --no-darknet-console
```

- `--once`: versucht jede aktuell fällige Aufgabe einmal und beendet sich.
- `--no-ui`: startet das Control Center nicht automatisch.
- `--lang de|en`: setzt die Sprache dauerhaft.
- `--agree-exploit-risk`: erlaubt ausdrücklich den dokumentierten
  SF‑1-Save-Eingriff. Details: [[Manuelle Schritte und Risiken|Deutsch-Manuelle-Schritte-und-Risiken]].
- Der frühere Tippfehler `--aggree-exploit-risk` bleibt als Alias gültig.
- `--darknet-console`: speichert und aktiviert die kontextabhängige
  [[Darknet-Konsole|Modul-Darknet-Konsole]].
- `--no-darknet-console`: deaktiviert die gespeicherte Konsole wieder.

## Automatische Updates

Ab 32 GiB Home-RAM prüft autoDoIt standardmäßig alle 15 Minuten `version.txt`
auf dem konfigurierten GitHub-Branch. Nur bei einer neuen Version werden die
Laufzeitdateien geladen und validiert. Netzwerkfehler lassen die laufende
Installation unverändert.

Der Countdown und der letzte Status stehen im Control Center. Abschalten:

```js
autoUpdateEnabled: false
```

in `core/config.js`.

## Installation prüfen

```text
run tools/self-test.js
```

Der Selbsttest prüft Dateien, Netzwerk, verfügbare APIs und RAM-Kosten, ohne
etwas zu kaufen oder einen Reset auszulösen.
