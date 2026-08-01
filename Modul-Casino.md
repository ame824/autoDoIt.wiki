# Casino / Casino

**Deutsch:** `special/manage-casino.js` reist nach Aevum, öffnet Blackjack, setzt maximal 90% des Geldes bis zum Limit, speichert Gewinne und lädt Verluste neu. Nach dem Gewinnziel wechselt ausschließlich dieses Modul auf Stats und schreibt einen Abschlussmarker.

**English:** `special/manage-casino.js` travels to Aevum, opens blackjack, wagers at most 90% of cash up to the cap, saves wins, and reloads losses. Only this module moves to Stats after reaching its target and writes a completion marker.

Exclusive module: other scheduler tasks pause while the casino owns the UI/save cycle.
