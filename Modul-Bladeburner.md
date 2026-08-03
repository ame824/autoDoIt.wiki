# Bladeburner / Bladeburner

**Deutsch:** `special/manage-bladeburner.js` koordiniert getrennte Phasen für Beitritt/Grundzustand, Skillpunkte und Aktionswahl. So wird immer nur die gerade benötigte Bladeburner-API-Datei geladen. Die Aktionsphase hält Stamina und Erfolgschancen sicher und wählt General-, Contract- oder Operation-Aktionen.

**English:** `special/manage-bladeburner.js` coordinates separate bootstrap, skill-spending, and action-selection phases, so only the currently needed Bladeburner API file is loaded. The action phase protects stamina and success chance while selecting General, Contract, or Operation actions.

Primary in BN6/BN7; the current action remains visible in Overview.

Phase workers: `workers/bladeburner-bootstrap.js`, `workers/bladeburner-skills.js`, and `workers/bladeburner-action.js`.
