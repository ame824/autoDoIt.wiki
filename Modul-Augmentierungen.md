# Augmentierungen / Augmentations

**Deutsch:** `tasks/manage-augmentations.js` wechselt als kleiner Koordinator zwischen Kauf und Installation. Der Kauf-Worker verwendet denselben vorberechneten Fraktionsplan wie die Fraktionsarbeit. Er kauft erreichbare spezifische Augmentierungen; `The Red Pill` hat im Abschlusskorridor Vorrang vor billigeren Zielen. Darknet-Labyrinthbelohnungen werden sofort installiert. Normale Runs starten mit einer Schwelle von fünf, nutzen früh vier, warten in den ersten zwei Stunden von BN8 beziehungsweise beim ersten BN9-Reset auf bis zu sieben und senken die Schwelle in langen Runs alle 90 Minuten bis mindestens zwei. Jede neu gekaufte NeuroFlux-Governor-Stufe zählt einzeln. Ein Reset startet `autoDoIt.js` erneut; gespeicherte Optionen bleiben erhalten.

**English:** `tasks/manage-augmentations.js` is a small coordinator alternating between purchase and installation. The purchase worker reuses the same prepared faction plan as faction work. It buys reachable specific augmentations; `The Red Pill` overrides cheaper targets in the completion corridor. Darknet labyrinth rewards install immediately. Normal runs start at five, use four during the early window, wait for up to seven during the first two hours of BN8 or the first BN9 reset, and reduce the threshold every 90 minutes down to two during slow runs. Every newly purchased NeuroFlux Governor level counts separately. A reset restarts `autoDoIt.js`; persisted options remain active.

NeuroFlux Governor is a final-stage purchase, never a blocker for specific augmentations.

Phase workers: `workers/augmentation-purchase.js` and `workers/augmentation-install.js`.
