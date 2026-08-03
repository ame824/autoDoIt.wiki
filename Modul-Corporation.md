# Corporation / Corporation

**Deutsch:** `special/manage-corporation.js` ist ein RAM-armer Koordinator. Kurze Worker gründen Agriculture, erweitern Städte/Lager/Büros, pflegen Mitarbeiter, kaufen Upgrades und Materialien, nehmen Investitionen an und bauen später Tobacco-Produkte mit Forschung und Verkauf auf. Lehnt die v3-API die Gründung ab, zeigt der Bootstrap-Worker den konkreten `canCreateCorporation()`-Status und wartet gedrosselt auf den nächsten Versuch; fehlende Detailzeilen können den Notifier nicht mehr mit `details is not iterable` beenden.

**English:** `special/manage-corporation.js` is a RAM-light coordinator. Short workers establish Agriculture, expand cities/warehouses/offices, maintain employees, buy upgrades and materials, accept investments, and later build Tobacco products with research and sales. If the v3 API rejects creation, the bootstrap worker reports the exact `canCreateCorporation()` status and waits for a throttled retry; missing detail lines can no longer terminate the notifier with `details is not iterable`.

Only one expensive corporation phase runs at a time, preventing combined API RAM costs from exploding.
