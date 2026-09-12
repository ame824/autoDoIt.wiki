# Coding Contracts / Coding Contracts

**Deutsch:** `special/manage-contracts.js` findet `.cct` auf allen gescannten Hosts und löst sämtliche bekannten v3.0.1-Typen lokal. Unbekannte Typen werden nie geraten; nach einer abgelehnten Antwort stoppt der Zyklus sofort.

**English:** `special/manage-contracts.js` finds `.cct` files across all scanned hosts and locally solves every known v3.0.1 type. Unknown types are never guessed; the cycle stops immediately after a rejected answer.

The solvers do not need formulas or Source-File 4.

## Prüfung / Verification

**Deutsch:** Die 30 Solver werden zusätzlich mit deterministischen Belastungstests geprüft. Unabhängige Test-Orakel kontrollieren zufällig erzeugte Zahlen-, Aktien-, Pfad-, Graph-, Matrix-, Ausdrucks-, Hamming-, Kompressions- und Verschlüsselungsverträge. Der öffentliche devmount Contract Solver dient nur als unabhängige Vergleichsquelle und unterstützt aktuell 28 Typen; die beiden neueren v3-Typen `Total Number of Primes` und `Largest Rectangle in a Matrix` prüft autoDoIt direkt gegen den offiziellen Bitburner-Stand. Es wurde kein fremder Solvercode übernommen.

**English:** All 30 solvers are additionally covered by deterministic stress tests. Independent test oracles validate generated numeric, stock, path, graph, matrix, expression, Hamming, compression, and encryption contracts. The public devmount Contract Solver is used only as an independent comparison source and currently covers 28 types; autoDoIt checks the two newer v3 types, `Total Number of Primes` and `Largest Rectangle in a Matrix`, directly against the official Bitburner definitions. No third-party solver code was copied.
