# WXCC Supervisor Administration — 0.3.2 / Engineering Preview

**Nicht produktionsfreigegeben.** v0.3.2 entkoppelt SDK-Verbindung und Widget-Navigation, ergänzt einen begrenzten Wiederverbindungsversuch und maskierte Netzwerkdiagnose. API-Baseline und ACL-Schutz bleiben erhalten. Zwei CRUD-Editoren; übrige gemappte Listenmodule lesend. 65 lokale Tests und Syntaxprüfung bestanden. Produktions-Build nicht erstellt: esbuild fehlt. Live-Test ausstehend. [Update v0.3.2](docs/update-v032.md).

## Voraussetzungen und Installation

Node.js >=22, npm, HTTPS-Static-Hosting, Webex Contact Center Supervisor Desktop, aktuelle Cisco-Dokumentation und ein Test-Tenant. Ein Backend oder zusätzlicher Token ist nicht erforderlich/vorgesehen. In einer Umgebung mit Internetzugriff:

```sh
npm install     # erzeugt das Lockfile erstmals; prüfen und versionieren
npm ci          # nach erfolgreicher Lockfile-Erstellung
npm run lint    # Syntaxprüfung
npm test        # Node-Unit- und API-Client-Tests mit Test-Fixtures
npm run build   # bündelt SDK + Widget mit esbuild nach dist/
npm run preview # lokaler statischer HTTP-Server; kein echter Desktop
```

Das erwartete Bundle heißt `dist/wxcc-supervisor-admin.js`. Erst nach erfolgreichem Build und Tests im Desktop hosten. `npm run dev` startet denselben statischen Server; ohne Desktop-Kontext gibt es absichtlich keine simulierte Anmeldung. Nicht mit Produktionsdaten testen.

## Integration

`desktop-layout/supervisor-page.fragment.json` enthält ein Nav-/Page-Fragment, kein vollständiges Tenant-Layout. Vor Integration bestehendes Layout sichern. Script-URL auf den eigenen HTTPS-Host setzen; `region` wird über `$STORE.app.datacenter`, `orgId` über `$STORE.agent.orgId` übergeben (US1/EU1/EU2 implementiert). Das bereits funktionierende Layout kann unverändert bleiben; das mitgelieferte Fragment verwendet den div-Container ohne useFlexLayout. Layout-Syntax und STORE-Bindings mit der aktuellen Cisco-Dokumentation und dem eigenen Tenant prüfen. Nur einem Test-Supervisor zuweisen. Details in `docs/deployment.md`.

## Komponenten

- `src/sdk.js`: offizielles SDK, Tokenabruf, Lifecycle, Locale.
- `src/core.js`: Ressourcenregister, API-Client, serverseitiger Identitäts-/ACL-Abgleich, Payloads.
- `src/schema-manager.js`: mitgelieferte Baseline, IndexedDB, ETag, SHA-256, Vertragsvergleich und Änderungshistorie.
- `src/index.js`: native Web Component, Navigation, Diagnose, Formulare, Theme.
- `tests/`: lokale Tests, keine Produktions-Mocks.
- `docs/`: technische Grenzen, Sicherheit, API- und Permission-Matrix, Abnahme.

## API-Inventar erweitern

Offizielle OpenAPI-Datei lokal herunterladen (siehe `docs/api-inventory.md`). Danach `npm run inventory -- /path/to/webex-contact-center.json`. Generator listet dokumentierte Operationen; sie müssen noch nach Tags und Scope klassifiziert und auf SDK-/Browser-Kompatibilität untersucht werden. Keine automatische Freischaltung von generierten Operationen.

## Sicherheitsprinzip

Nur SDK-Token im Speicher; Requests nur an fest erlaubte regionale Cisco HTTPS-Hosts. Kein Write-Probe, keine zusätzlichen Zugangsdaten. Ein List-GET schaltet keine Mutation frei. Ein Schreibvorgang erfordert explizites passendes ACL-EDIT und Objektberechtigung, erneute ACL-Abfrage, Formularvalidierung und Nutzerbestätigung. Scope und tatsächliche Berechtigung bleiben serverseitig zu prüfen. Bei unklarer Identität/ACL werden Schreibfunktionen gesperrt.

## API-Baseline und automatische Updates (0.3.1)

Die mitgelieferte `schemas/webex-contact-center.json` entspricht bytegenau der vom Auftraggeber bereitgestellten OpenAPI-Datei. Sie wird beim Build direkt in das JavaScript-Bundle integriert. Der Schema Manager nutzt die öffentliche Cisco-Quelle und optional den fest zugelassenen Spiegel auf dem Widget-Webserver, niemals den SDK-Token. Prüfung beim Start (24-Stunden-TTL) und alle 24 Stunden bei gemountetem Widget; manueller Check in der Diagnose. Ein öffentlicher Cache speichert die letzte geprüfte Spezifikation, ETag, SHA-256 und bis zu zwölf Änderungseinträge. Netzwerk-/Cache-Fehler beeinträchtigen die Verfügbarkeit der Baseline nicht. Änderungen an implementierten API-Verträgen werden konservativ als prüfpflichtig behandelt und sperren betroffene Schreiboperationen; neue Operationen werden nicht automatisch freigeschaltet. Die vorhandenen ressourcenspezifischen Formulare sind weiterhin fest implementiert. Die Baseline kann in der Diagnose wiederhergestellt werden, ohne bekannte Vertragskonflikte zu entsperren. Browser-CSP/CORS und IndexedDB müssen im echten Desktop noch geprüft werden.

## Release-Dokumentation

- [Aktuelles Update v0.3.1](docs/update-v031.md)
- [Historisches Update v0.3.0](docs/update-v030.md)
- [Aktuelle Testergebnisse](docs/test-results-v031.txt)
- [Aktuelle Syntaxprüfung](docs/lint-results-v031.txt)
- [Build-Protokoll](docs/build-results-v031.txt)
- [Technische Grenzen](docs/technical-limitations.md)

## v0.3.3
The active widget uses the bundled API baseline exclusively; previous schema update instructions are superseded. See docs/update-v033.md.

## v0.3.4
Native fetch receiver fixed. Resource Collection list is the first read-only connectivity test; only IDs assigned by the verified ACL are fetched individually. Visible collections are not treated as authorization. The effective ACL returned by Cisco remains authoritative; collection detail is diagnostic and a prerequisite for enabling modules. Resource lists load on demand, not at startup. Static schema, SDK reconnect and existing desktop layout remain unchanged. Flow, sub-flow and function use different API route families and are not implemented. Existing editors remain limited to business hours and CAD variables. No live tenant test.

## v0.3.5
Visible collection details are loaded before user/ACL verification. They are discovery hints, not proof of profile assignment. If the user endpoint is forbidden, candidate modules can be opened in read-only mode; the actual Cisco list endpoint must authorize access. No write operation is enabled without the existing verified ACL checks. A forbidden list affects only that module. API connectivity and ACL indicators are separate. No schema network updates or layout changes.

## v0.3.7 – Dynamic supervisor ACL

No static agent or profile properties. Active SUPERVISOR profiles only. Prefer verified current-user assignment if accessible; on HTTP 403 select exactly one eligible profile as a candidate, never merge profiles. Candidate ACL guides UI and limits explicit user-requested mutations; Cisco independently authorizes each operation using the current user's own token. Candidate assignment is not verified and is displayed as such. Multiple candidates without verified assignment remain read-only. No automatic write probes. Existing editors: Business Hours and Global Variables.

## v0.3.8
See [update notes](docs/update-v038.md) for editor validation and conflict checks.

## v0.3.9
Versionless updates use the server's lastUpdatedTime as the primary conflict indicator when both snapshots have valid timestamps. Otherwise compare editable snapshots, normalizing weekday order and empty optional Business Hours references. Local conflict diagnostics distinguish version, timestamp and snapshot changes. This is a best-effort preflight, not atomic concurrency control; equal timestamps can conceal changes. ACL and SDK behavior are unchanged.

## v0.3.10 – Clean UI
The status toolbar (including theme selector and manual permission refresh) and Diagnostics navigation are hidden by default. The initial page is a neutral module-selection screen. Desktop/system theme synchronization, permission checks, network and validation logging, and CRUD logic remain unchanged. For maintenance only, set `data-debug="true"` on the widget element to restore the controls and Diagnostics entry. Remove the attribute to hide them again. No desktop layout change is needed for normal use.

## v0.3.11 – Visual refresh

Local inline SVG icons, original headset emblem (not an official Cisco logo), accent colors, active navigation, and refined tables and forms. No new dependencies or layout changes. Existing debug visibility and business logic unchanged.
