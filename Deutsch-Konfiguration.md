# Konfiguration

Die sicheren Standardwerte befinden sich in `core/config.js`. Nach Änderungen
an dieser Datei autoDoIt neu starten. Ein späteres GitHub-Update kann lokale
Änderungen überschreiben; eigene Werte daher vorher sichern.

## Zentrale Manager-Schalter

Jeder vom Scheduler gestartete Manager besitzt unter `CONFIG.managers` einen
eigenen Schalter. `false` entfernt ihn vollständig aus Startplanung,
Dashboard-Zählung und dynamischem Home-RAM-Ziel. Beispiel für Hacknet:

```js
managers: Object.freeze({
  // ...
  hacknet: false,
  // ...
}),
```

Nach der Änderung `autoDoIt.js` neu starten. Verfügbare Schlüssel:

```text
ramCheck, jobAdvisor, crimeAdvisor, casino, autoUpdater, exploits,
networkRoot, workerDeployment, contracts, starterHacking, hacking,
programs, homeRam, homeCores, backdoors, factions, crime, jobs,
augmentations, progression, purchasedServers, hacknet, gang, darknet,
stanek, sleeves, bladeburner, corporation, stocks, ipvgo
```

`starterHacking` und `hacking` sind absichtlich getrennt, damit nur der
4-GiB-Startmanager oder nur der normale Hacking-Manager deaktiviert werden
kann. Sind beide `false`, zählen auch Hack/Grow/Weaken/Share nicht mehr zum
RAM-Ziel. Die vorhandenen Spezialschalter `casinoEnabled`, `autoUpdateEnabled`,
`darknetEnabled`, `ipvGoEnabled` und `exploitsEnabled` bleiben zusätzlich
gültig. Sobald einer der beiden zugehörigen Schalter `false` ist, läuft der
Manager nicht. `run tools/self-test.js` zeigt alle deaktivierten Manager an.

## Scheduler und Oberfläche

| Einstellung | Standard | Bedeutung |
| --- | ---: | --- |
| `schedulerTickMs` | `500` | Grundtakt des Schedulers |
| `failedTaskRetryMs` | `3000` | Wartezeit nach fehlgeschlagenem Start |
| `managerSpeedMultiplier` | `4` | teilt die normalen Manager-Intervalle durch vier |
| `minimumManagerIntervalMs` | `500` | verhindert CPU-intensive Busy-Loops |
| `maxTasksPerTick` | `6` | parallele Startgrenze im Vollbetrieb |
| `mediumMaxTasksPerTick` | `3` | Startgrenze der Mittelstufe |
| `lightweightModeHomeRam` | `32` | Untergrenze der leichten Startphase |
| `fullModeHomeRam` | `128` | Mindestbasis für Vollbetrieb |
| `fullModeHomeRamUpgradeThreshold` | `0.80` | erweitert Home im Vollbetrieb bei über 80 % Auslastung |
| `dashboardMinimumHomeRam` | `32` | RAM-Grenze für automatisches Dashboard |
| `overviewStatsEnabled` | `true` | Effizienzblock in Bitburners Overview |

Das tatsächliche Vollbetriebsziel wird zusätzlich dynamisch aus allen
aktivierten Modulen berechnet.

Der Standard läuft im **Turbo-Modus ×4**. Spielaktionen mit eigener Dauer wie
`hack()`, Fraktionsarbeit oder Bladeburner-Aktionen werden nicht künstlich
abgebrochen; beschleunigt werden Erkennung, Planung, Nachkauf, Phasenwechsel und
Reaktion auf abgeschlossene Aktionen. Für ein ruhigeres System kann
`managerSpeedMultiplier` auf `1` gesetzt werden.

## Automatische Updates

| Einstellung | Standard |
| --- | --- |
| `autoUpdateEnabled` | `true` |
| `autoUpdateIntervalMs` | `15 * 60_000` |
| `autoUpdateRepository` | `"ame824/autoDoIt"` |
| `autoUpdateBranch` | `"main"` |

## Hacking

| Einstellung | Standard | Bedeutung |
| --- | ---: | --- |
| `hackMoneyFraction` | `0.10` | Zielanteil pro Hack-Batch |
| `growMoneyThreshold` | `0.75` | Unterhalb davon wird Geld aufgebaut |
| `securityTolerance` | `5` | erlaubter Abstand zur Minimalsicherheit |

Ein kleiner Anfänger-Spielstand kann absichtlich nur `foodnstuff` oder einen
ähnlichen frühen Server verwenden. Der Manager bewertet Gewinn, Chance, Zeit,
Sicherheit und Threadbedarf; mehr gerootete Server sind hauptsächlich
zusätzliche Worker-Hosts und nicht automatisch bessere Geldziele.

## Infrastruktur und Budgets

Wichtige Standardwerte:

- Cloudserver beginnen bei `2` GiB.
- Im normalen Betrieb dürfen Cloudserver bis zu 15 % des aktuellen Geldes
  verwenden.
- Während RAM-Fokus erhalten Cloudserver und Hacknet jeweils 1 % pro Pass.
- Ungenutztes Infrastruktur-Budget wird bis 15 % angespart.
- Home-RAM nutzt während des Ausbaus bis zu 25 % und schützt eine Reserve.
- Hacknet verwendet normal 5 %.
- Aktien verwenden 10 %, Gang-Ausrüstung, Sleeve-Augs und weitere kleine
  Systeme besitzen eigene begrenzte Budgets.

Diese Grenzen verhindern, dass ein einzelnes Modul das gesamte
Augmentations- oder Fortschrittsgeld ausgibt.

## Augmentations

```js
minimumAugsBeforeInstall: 5
augmentationMoneyReserve: 1_000_000
augmentationQuickInstallWindowMs: 20 * 60_000
augmentationQuickInstallThreshold: 4
augmentationThresholdDecayMs: 90 * 60_000
augmentationMinimumAdaptiveThreshold: 2
augmentationPatientNodeWindowMs: 2 * 60 * 60_000
```

Normale Augmentations werden gesammelt und gruppenweise installiert. Mehrere
wartende NeuroFlux-Stufen zählen dabei einzeln zur Mindestanzahl, obwohl die
Spieloberfläche sie in einer Zeile zusammenfasst.
Darknet-Labyrinth-Belohnungen werden unabhängig davon sofort installiert, weil
dies für ihren Fortschritt notwendig ist. BN8 und der erste BN9-Reset erhöhen
die Schwelle im zweistündigen Geduldsfenster auf sieben. Lange Runs senken sie
alle 90 Minuten bis auf zwei.

## Casino

```js
casinoEnabled: true
casinoMinimumMoney: 1_000_000
casinoMaximumBet: 100_000_000
casinoTargetEarnings: 10_000_000_000
casinoReloadDrawdownBets: 6
casinoReloadBankrollRatio: 0.35
```

`casinoEnabled: false` deaktiviert die sichtbare Blackjack-Automatik samt
Save/Reload-Startphase. `casinoReloadDrawdownBets` begrenzt den noch nicht
gesicherten Rückgang in Einheiten des Maximaleinsatzes. Der zusätzliche
`casinoReloadBankrollRatio` schützt kleine Kontostände: Unter 35 % des Geldes
am letzten Speicherpunkt wird ebenfalls neu geladen. Gewinne werden nur bei
einem neuen Casino-Höchststand gespeichert.

## IPvGO und Darknet

```js
ipvGoEnabled: true
ipvGoBoardSize: 9
darknetEnabled: true
darknetAutoStormSeed: true
darknetWorkerScanMs: 1_000
darknetWorkerReseedMs: 7_500
bn15LabyrinthCharismaTargets: [300, 600, 1_500, 2_500, 3_000]
```

Die fünf Werte sind die exakten Charisma-Schwellen der aufeinanderfolgenden
Labyrinthbelohnungen. autoDoIt trainiert nur bis zur aktuellen Schwelle, weil
die danach sofortige Augmentierungsinstallation den Charakter ohnehin
zurücksetzt. Für maximales Tempo wird Volhavens ZB Institute bevorzugt; ohne
Reisegeld läuft ein verfügbarer lokaler Leadership-Kurs weiter.

Die Gegnerliste, Worker-Grenzen, Scan-Intervalle, Labyrinth-Schrittgrenze und
STORM_SEED-Sicherheitsverzögerung sind ebenfalls im selben Block konfigurierbar.
Wer Darknet ausschließlich manuell spielen möchte, setzt `darknetEnabled` auf
`false`.

## Source-File -1

```js
exploitsEnabled: false
```

Die Exploit-Automatisierung ist standardmäßig vollständig deaktiviert. Wer
Source-File -1 automatisch bearbeiten lassen möchte, muss den Wert bewusst auf
`true` setzen. Bei `false` wird das Modul weder geplant noch in das Home-RAM-Ziel
eingerechnet. Der riskante Save-Eingriff wird dadurch **noch nicht**
freigegeben; dafür ist bei jedem Scheduler-Start zusätzlich ausdrücklich
`--agree-exploit-risk` nötig.

## Fraktionen, Firmen und BitNodes

- `preferredCityFactions` legt die bevorzugte Reihenfolge inkompatibler
  Stadtfraktionen fest.
- `companyTargets` und `jobFields` steuern Bewerbungen und Firmenarbeit.
- `bitNodeMilestones` legt Paare aus BitNode und Zielstufe fest. Die
  Automatisierungslogik erzwingt BN4 trotzdem zuerst bis SF4.3.
- `nodeRushXpSprintRatio` ist standardmäßig `0.75`: Danach wird das letzte
  Daedalus-/World-Daemon-Hackingdefizit mit reinem Hacking-EP-Modus beendet.
- Die Daedalus-Geldreserve ist kein fixer Konfigurationswert; sie wird über die
  v3-Einladungsanforderungen erkannt und verfällt ohne aktuellen State nach 30 s.

## Sprache

```text
run autoDoIt.js --lang de
run autoDoIt.js --lang en
```

Oder im Control Center `DE`/`EN` anklicken. Die Auswahl wird in einer
Datendatei gespeichert und gilt auch für Hinweise und Toasts.
## Optionale Darknet-Konsole

```text
run autoDoIt.js --darknet-console
```

Der Schalter wird in `/data/autoDoIt-darknet-console.txt` gespeichert und gilt
dadurch auch nach Augmentierungsresets und automatischen Updates. Die Konsole
öffnet sich nur auf der Darknet-Seite. Abschalten:

```text
run autoDoIt.js --no-darknet-console
```

Direkt nach Installation starten:

```text
run git-pull.js --start --darknet-console
```
