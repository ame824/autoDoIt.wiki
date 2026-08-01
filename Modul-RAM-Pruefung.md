# RAM-Prüfung / RAM Check

**Deutsch:** `tasks/check-home-ram.js` erkennt, ob Home-RAM in diesem BitNode automatisch kaufbar ist, und aktualisiert den sichtbaren Kaufstatus. Fehlt Singularity, nennt es den manuellen Ausbau als konkrete Aktion.

**English:** `tasks/check-home-ram.js` detects whether Home RAM can be purchased automatically in the current BitNode and updates the visible purchase state. Without Singularity it reports manual expansion as a concrete action.

Runs in every mode every 30 seconds; it never spends money itself.
