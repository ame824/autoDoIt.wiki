# IPvGO / IPvGO

**Deutsch:** `special/manage-ipvgo.js` bleibt als kleiner dauerhafter Koordinator aktiv und startet für genau einen Zug `workers/ipvgo-turn.js`. Nur dieser kurzlebige Worker lädt die Go-API, bewertet Freiheiten und Gruppen und bevorzugt unmittelbare Gefangennahmen. Gegner rotieren durch die konfigurierte Liste.

**English:** `special/manage-ipvgo.js` stays alive as a small coordinator and launches `workers/ipvgo-turn.js` for exactly one move. Only that short-lived worker loads the Go API, evaluates liberties and groups, and favors immediate captures. Opponents rotate through the configured list.

No DOM clicking or synthetic keyboard input is used.
