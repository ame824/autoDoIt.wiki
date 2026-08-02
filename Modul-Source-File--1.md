# Source-File -1 / Source-File -1

**Deutsch:** `special/manage-exploits.js` ist standardmäßig deaktiviert und muss mit `exploitsEnabled: true` bewusst freigeschaltet werden. Danach versucht es sichere Exploits automatisch und erkennt den sichtbaren oder gespeicherten 11/11-Stand. Die drei Save-Eingriffe laufen ausschließlich nach zusätzlichem `--agree-exploit-risk`, erstellen vorher ein Backup und schreiben danach einen dauerhaften Abschlussmarker.

**English:** `special/manage-exploits.js` is disabled by default and requires a deliberate `exploitsEnabled: true` opt-in. It then automatically attempts safe exploits and detects visible or saved 11/11 progress. The three save edits run only with the additional `--agree-exploit-risk`, create a backup first, and then write a permanent completion marker.

The misspelled legacy alias `--aggree-exploit-risk` remains accepted.
