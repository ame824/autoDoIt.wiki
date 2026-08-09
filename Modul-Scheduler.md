# Scheduler / Scheduler

**Deutsch:** `autoDoIt.js` erkennt Home-RAM, BitNode und dauerhafte Abschlüsse. Er wählt Bootstrap, Leicht, Mittel oder Vollbetrieb und startet nur fällige Module, die neben Oberfläche und Scheduler in den RAM passen. Exklusive Aufgaben wie Casino blockieren parallele Module kurzzeitig. Startoptionen bleiben bei Updates erhalten.

Vor Modus-, RAM- und Prioritätsberechnung filtert der Scheduler alle unter `CONFIG.managers` auf `false` gesetzten Manager. Deaktivierte Phasenworker werden ebenfalls nicht in das dynamische RAM-Ziel eingerechnet.

**English:** `autoDoIt.js` detects Home RAM, BitNode, and permanent completion markers. It selects bootstrap, lightweight, medium, or full operation and starts only due modules that fit beside the UI and scheduler. Exclusive work such as the casino temporarily blocks parallel modules. Start options survive updates.

Before mode, RAM, and priority calculation, the scheduler filters every manager set to `false` under `CONFIG.managers`. Disabled phase workers are also excluded from the dynamic RAM target.

Options: `--once`, `--no-ui`, `--lang de|en`, `--agree-exploit-risk`, `--darknet-console`, `--no-darknet-console`.
