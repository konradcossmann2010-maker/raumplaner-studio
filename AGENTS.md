# Raumplaner Studio: Hinweise für Claude und Codex

## Second Brain zuerst

Konrads gemeinsamer Einstieg für Claude und Codex ist der OneDrive-Ordner **Second Brain** (in Claude über den Microsoft-365-Connector, nach dem Ordnernamen suchen).

- **Zu Beginn** einer Arbeitsrunde dort `START.md` lesen, dann in `PROJEKTE.md` den Abschnitt „Raumplaner Studio“.
- **Am Ende** diesen Abschnitt aktualisieren: Datum, Quelle, Stand (Bestätigtes und Unbestätigtes getrennt), nächste Schritte. Nur diesen Abschnitt ändern, andere Einträge behalten, keine Passwörter oder Zugangsdaten eintragen (Regeln in `AGENTS.md` im Ordner).
- Ist der Ordner nicht erreichbar, das klar sagen und keine Änderung dort behaupten.

## Das Projekt

- React und TypeScript in `src/`, Server als Cloudflare Worker in `server/` (D1-Datenbank `DB`, R2-Speicher `BUCKET`, Schema in `db/` und `drizzle/`), Build mit esbuild (`scripts/build.mjs`).
- Die Offline-Einzeldatei `dist/raumplaner-offline.html` läuft ohne Netz und ohne Anmeldung: keine externen Anfragen, keine API-Schlüssel, keine kostenpflichtigen Dienste. Die Browsertests zählen die Anfragen.
- `public/raumplaner-geteilt.html` stammt aus einer anderen Quelle und wird nur als Ganzes ersetzt (README, Abschnitt „Geteilte HTML-Version direkt öffnen“).
- `LOCAL_DEV` in `wrangler.json` ist nur für den lokalen Start; im Onlinebetrieb darf es nicht gesetzt sein.
- Sprache: Oberfläche, Commits und Doku auf Deutsch, für Konrad geschrieben. Nach jeder Runde oben in `FORKonrad.md` erklären, was sich geändert hat und warum, und ehrlich sagen, was nicht getestet werden konnte.

## Prüfen

```sh
npm ci
npm run check          # TypeScript
npm test               # Unit-Tests (vitest)
npm run build
npm run test:browser   # alle Offline-Browsertests; vorhandenes Chromium über CHROMIUM_PATH
```

Online-Modus wie in der CI: `npm run db:local`, `npm run dev` (http://127.0.0.1:8787), dann `node scripts/smoke.mjs` und `node scripts/edge-cases.mjs`. Die GitHub-Action „Prüfungen“ macht alles davon bei Pull Requests und auf `main`.
