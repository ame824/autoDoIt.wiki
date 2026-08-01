# Darknet-Konsole / Darknet Console

**Deutsch:** Die optionale `ui/darknet-console.js` öffnet sich automatisch, sobald die Darknet-Netzkarte sichtbar ist. Sie zeigt authentifizierte Server und die tiefste sichtbare Ebene. Ein Klick verbindet das normale Terminal über `home`, `darkweb` und einen gültigen authentifizierten Pfad; Stasis-Links werden direkt genutzt. Beim Verlassen der Seite schließt sich das Fenster.

**English:** The optional `ui/darknet-console.js` opens automatically while the Darknet map is visible. It shows authenticated servers and the deepest visible level. A click connects the normal terminal through `home`, `darkweb`, and a valid authenticated route; stasis links are used directly. The window closes when leaving the page.

Enable and persist: `run autoDoIt.js --darknet-console`<br>
Install and start: `run git-pull.js --start --darknet-console`<br>
Disable: `run autoDoIt.js --no-darknet-console`

Terminal switching needs BitNode 4 or Source-File 4. The map reader depends on Bitburner v3's visible React/DOM structure and does not alter passwords or crawler logic.
