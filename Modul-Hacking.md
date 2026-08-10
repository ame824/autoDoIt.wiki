# Hacking-Manager / Hacking Manager

**Deutsch:** `tasks/manage-hacking.js` bewertet gerootete und erreichbare Geldserver, berücksichtigt Chance, Zeit, Wachstum und Fortschrittsziele und plant HGW-Arbeit. Frühe Runs wählen deshalb oft `foodnstuff`; stärkere Runs wechseln automatisch zu wertvolleren Zielen. Ab 75 % des letzten Daedalus- oder World-Daemon-Hackingziels wechselt er bewusst auf das schnellste gültige Weaken-Ziel und füllt allen freien Worker-RAM mit Hacking-EP-Threads.

**English:** `tasks/manage-hacking.js` scores rooted, reachable money servers using chance, time, growth, and progression goals, then plans HGW work. Early runs may therefore favor `foodnstuff`; stronger runs automatically move to more valuable targets. At 75% of the final Daedalus or World Demon Hacking goal, it deliberately selects the fastest valid weaken target and fills all free worker RAM with Hacking-XP threads.

**Deutsch:** Sobald das dynamische Vollbetriebsziel erreicht ist, reserviert der Hacking-Manager auf `home` den gemeinsam berechneten RAM aller Manager und Phasen-Worker. Nur die verbleibende Kapazität wird mit Hack/Grow/Weaken gefüllt. Bereits laufende Worker enden normal und geben den geschützten Bereich danach frei. Andere gerootete Server behalten ihre gesamte freie Kapazität für Hacking-Worker.

**English:** Once the dynamic full-operation target is reached, the hacking manager protects the jointly calculated RAM requirement of all managers and phase workers on `home`. Only the remaining capacity is filled with Hack/Grow/Weaken. Existing workers finish normally and release the protected area afterwards. Other rooted servers keep all of their free capacity for hacking workers.

More rooted servers mainly add worker RAM and target choice; attacking every server would not automatically increase profit.
