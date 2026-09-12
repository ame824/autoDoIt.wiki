# Home-RAM / Home RAM

**Deutsch:** `tasks/manage-home-ram.js` spart parallel zum BitNode-Ziel auf ein dynamisches RAM-Ziel, das alle relevanten Module gleichzeitig berücksichtigt. Es kauft mehrere Stufen, solange Budget und Singularity es erlauben. Nach Erreichen des Vollbetriebsziels bleibt die Überwachung aktiv: Steigt die echte Home-Auslastung über 80 %, kauft es genau eine weitere RAM-Stufe und prüft danach neu. Sein eigener Script-RAM zählt bei dieser Messung nicht mit.

**English:** `tasks/manage-home-ram.js` saves toward a dynamic RAM target that can hold all relevant modules while progressing the BitNode in parallel. It buys multiple levels while budget and Singularity allow. Monitoring remains active after reaching full operation: when actual Home utilization exceeds 80%, it buys exactly one more RAM level and evaluates the load again. Its own script RAM is excluded from that measurement.

Hacknet and cloud servers retain their own small budgets while RAM focus is active.
