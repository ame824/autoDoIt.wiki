# Aktien / Stocks

**Deutsch:** `special/manage-stocks.js` wechselt zwischen einer Zugangsphase und dem eigentlichen Trader. Dadurch wird die teure Handelslogik nicht geladen, während lediglich Marktzugänge fehlen. Gehandelt wird nur mit ausreichend verlässlichen 4S-Daten; während Home-RAM-Fokus pausieren spekulative Ausgaben.

**English:** `special/manage-stocks.js` alternates between an access phase and the actual trader, avoiding the expensive trading logic while only market access is missing. It trades only with sufficiently reliable 4S data; speculative spending pauses while Home RAM is the focus.

Primary in BN8; money reserves remain protected.

Phase workers: `workers/stock-access.js` and `workers/stock-trader.js`.
