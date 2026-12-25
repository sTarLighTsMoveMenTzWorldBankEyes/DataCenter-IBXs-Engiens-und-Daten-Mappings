# 05 · STOE-1.0 Integration & Agent Orchestration (`v0.2`)

Dieses Dokument verankert die im Referenz-Repository (`README.md`, ab Zeile 2971) definierte **STOE-1.0**-Semantik (*State-/Transformation-Oriented Engine*) als verbindliche Zustands- und Transformationsschicht von NEURAL REVOLUTION `v0.2`.

## 1. Normatives Mapping der STOE-1.0-Kernbegriffe

| STOE-Begriff | Technische Umsetzung in `v0.2` |
| :--- | :--- |
| `Actor` / `Identity` | `actor_id` + `auth_context.subject` (Mensch, `CloneBot`, Dienst, Worker) |
| `Device Context` | Strukturiertes `attestation_result` (kein pauschales `device_attested: true`) |
| `Consent` / `Policy` | Policy-Regeln in `NAVI_ON_CORE` (`security_policy`) |
| `Session` | Zeitlich begrenztes Scope-Token mit `room_id`, `exp`, `scopes[]` |
| `Capability` | Feingranulare Berechtigung (`module:read`, `pipeline:start-isolated`, …) |
| `Room` | Isolierter Mandanten-/Projektkontext (`room:<name>`) |
| `Bridge` | Explizite, policy-kontrollierte Verbindung zwischen zwei `Rooms` *(niemals pauschales Vertrauen!)* |
| `Resource` | `UniversalResourceV2` (`urn:nr:...`) |
| `State` / `Transition` | `stoe_state` + `stoe_transition` (`from_state`, `to_state`, `expected_revision`) |
| `Loop` / `Multi-Loop` | Kontrollierte Rückkopplungsschleife (`loop_id`), z. B. `3 Green / 3 Evergreen` |
| `Transformation` | Isolierter Arbeitsschritt in `09_TRANSFORM` mit Eingabe-/Ausgabe-SHA-256 |
| `BackLink` | Unveränderlicher Querverweis / Kausalitäts-Link in `MOD-13 BACKLINKS` |
| `Trace` / `Evidence` | `otel.trace_id` + Prüf-/Messnachweise (`ECHOLOOP`, `BACKLINKS`) |
| `Conflict` | Konkurrierende Transition auf veralteter `expected_revision` |
| `Quarantine` | Isolierter Sperrzustand bei Sicherheits-, Konflikt- oder Integritätsverstoß |
| `Approval` | Vorgangsbezogene, nicht automatisch übertragbare menschliche Freigabe (`approval_ref`) |

## 2. Verbindlicher Zustandsautomat (`stoe_state`)

```mermaid
stateDiagram-v2
    [*] --> registered
    registered --> active: "ACTIVATE + Auth (+ Approval falls critical)"
    active --> idle: "Keine aktiven Jobs"
    idle --> active: "Neuer autorisierter Job"
    active --> suspended: "Wartung / Quota-Pause"
    idle --> suspended: "Wartung"
    suspended --> active: "Freigabe + Healthcheck"
    active --> quarantined: "Konflikt / Policy- oder Integritätsfehler"
    idle --> quarantined: "Integritätsfehler"
    suspended --> quarantined: "Sicherheitsalert"
    quarantined --> idle: "Analyse abgeschlossen + Human Approval"
    quarantined --> retired: "Dauerhafte Außerbetriebnahme"
    idle --> retired: "EOL / Archivierung"
    suspended --> retired: "EOL / Archivierung"
    retired --> [*]
```

## 3. State Management & Konfliktauflösung

- **Optimistic Concurrency Control:** Jede Zustandsänderung **MUST** `expected_revision` übergeben. Stimmt sie nicht mit der aktuellen Revision überein, lehnt das System mit `409 ERR_STATE_CONFLICT` ab.
- **`conflict_policy`:**
  - `optimistic-lock-reject` (Standard für unkritische Metadaten-Updates): Aufrufer liest aktuellen Zustand neu und entscheidet bewusst über Retry.
  - `quarantine-on-conflict` (Pflicht für `critical`/`restricted`-Ressourcen und parallele Agenten-Schreibzugriffe): Ressource wechselt in `quarantined`, ein `AUDIT_STREAM`-Record wird erzeugt, Freigabe erfordert manuelle Prüfung.
- **Room-Isolation & Bridges:** Ein Agent in `room:A` **MUST NOT** ohne explizite, zeitlich begrenzte `Bridge` mit eigenem Scope auf `room:B` zugreifen.

## 4. Agenten-Verträge (`CloneBots`, `MOD-14`)

Jeder Agent erhält pro Auftrag:
1. Ein kurzlebiges `scope_token` (nur lesender Zugriff auf freigegebene Quellen, schreibender Zugriff nur auf isolierten Branch/Workspace).
2. Eine definierte Budget-Grenze (`max_duration_s`, `max_memory_mib`, `max_retries`).
3. Verbot direkter Merges in `main`, direkter Deployments und direkter Steuerung physischer Hardware ohne verknüpfte `approval_ref`.
4. Pflicht zur Rückgabe von `{ diff_ref, test_report_ref, provenance_sha256 }`.
