# Augmentierungen / Augmentations

**Deutsch:** `tasks/manage-augmentations.js` wechselt als kleiner Koordinator zwischen Kauf und Installation. Der Kauf-Worker verwendet denselben vorberechneten Fraktionsplan wie die Fraktionsarbeit. Er kauft erreichbare spezifische Augmentierungen, behandelt Darknet-Labyrinthbelohnungen sofort und normale Augs in Gruppen von standardmäßig fünf. Jede neu gekaufte NeuroFlux-Governor-Stufe zählt einzeln. Ein Reset startet `autoDoIt.js` erneut; gespeicherte Optionen bleiben erhalten.

**English:** `tasks/manage-augmentations.js` is a small coordinator alternating between purchase and installation. The purchase worker reuses the same prepared faction plan as faction work. It buys reachable specific augmentations, installs Darknet labyrinth rewards immediately, and batches normal augmentations in groups of five by default. Every newly purchased NeuroFlux Governor level counts separately. A reset restarts `autoDoIt.js`; persisted options remain active.

NeuroFlux Governor is a final-stage purchase, never a blocker for specific augmentations.

Phase workers: `workers/augmentation-purchase.js` and `workers/augmentation-install.js`.
