# Coding Contracts / Coding Contracts

**Deutsch:** `special/manage-contracts.js` findet `.cct` auf allen gescannten Hosts und löst sämtliche bekannten v3.0.1-Typen lokal. Unbekannte Typen werden nie geraten. Wird eine Antwort abgelehnt, sperrt autoDoIt exakt diesen Contract dauerhaft und verbraucht auch in späteren Automatisierungszyklen keinen weiteren Versuch. Ein neu erzeugter Contract am selben Ort wird anhand von Typ und Eingabedaten erkannt und normal bearbeitet.

**English:** `special/manage-contracts.js` finds `.cct` files across all scanned hosts and locally solves every known v3.0.1 type. Unknown types are never guessed. If an answer is rejected, autoDoIt permanently safety-locks that exact contract and spends no further attempts in later automation cycles. A newly generated contract at the same location is recognized by its type and input data and is processed normally.

The solvers do not need formulas or Source-File 4.

## Prüfung / Verification

**Deutsch:** Die 30 Solver werden zusätzlich mit deterministischen Belastungstests geprüft. Unabhängige Test-Orakel kontrollieren zufällig erzeugte Zahlen-, Aktien-, Pfad-, Graph-, Matrix-, Ausdrucks-, Hamming-, Kompressions- und Verschlüsselungsverträge. Der öffentliche devmount Contract Solver und ein freiwillig bereitgestellter Community-Solver dienten ausschließlich als unabhängige Vergleichsquellen. Die beiden neueren v3-Typen `Total Number of Primes` und `Largest Rectangle in a Matrix` prüft autoDoIt direkt gegen den offiziellen Bitburner-Stand. Es wurde kein fremder Solvercode übernommen; aus dem Community-Review entstand nur die eigenständige, über Manager-Neustarts beständige Sicherheitssperre.

**English:** All 30 solvers are additionally covered by deterministic stress tests. Independent test oracles validate generated numeric, stock, path, graph, matrix, expression, Hamming, compression, and encryption contracts. The public devmount Contract Solver and a voluntarily supplied community solver were used only as independent comparison sources. autoDoIt checks the two newer v3 types, `Total Number of Primes` and `Largest Rectangle in a Matrix`, directly against the official Bitburner definitions. No third-party solver code was copied; the community review only led to autoDoIt's independently designed safety lock that survives manager restarts.
