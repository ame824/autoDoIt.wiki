# Darknet-Automatisierung / Darknet Automation

**Deutsch:** `special/manage-darknet.js` verteilt RAM-arme Entry-Worker, öffnet `.cache`-Stashes, löst Passwortmodelle und das Labyrinth und delegiert teure Reallocation-, Migration-, Storm-Seed- und manuell angeforderte Stasis-Aktionen. Die optionale Konsole sendet nur einen Auftrag; der kurzlebige Stasis-Worker benötigt insgesamt 15,65 GiB und läuft auch auf Servern, auf denen statt des Vollcrawlers nur der leichte Entry passt. Danach wird derselbe Workertyp mit seiner bisherigen Threadzahl wiederhergestellt. Jede Verteilungsstufe kopiert den Stasis-Helfer mit, und Launcher ersetzen nach einem Update gezielt veraltete autoDoIt-Worker.

**English:** `special/manage-darknet.js` deploys RAM-light entry workers, opens `.cache` stashes, solves password models and the labyrinth, and delegates expensive reallocation, migration, Storm Seed, and manually requested stasis actions. The optional console only sends a request; the short-lived Stasis worker needs 15.65 GiB in total and also runs on servers that only fit the lightweight Entry instead of the full crawler. Afterwards, it restores the same worker type with its previous thread count. Every distribution stage copies the Stasis helper, and launchers selectively replace stale autoDoIt workers after an update.

See [[Modul-Darknet-Konsole]] for manual terminal navigation.
