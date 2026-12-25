# 02 · Core Module Specifications & API Contracts (`MOD-01`..`MOD-14`)

Alle lokalen/internen HTTP-Schnittstellen nutzen JSON über HTTPS (`mTLS`) oder Unix Domain Sockets (`ipc`) mit `Content-Type: application/json`, `X-Request-Id`, `traceparent` (W3C Trace Context) und bei schreibenden Aufrufen `Idempotency-Key`.

## Einheitliches Fehlerformat

```json
{
  "error_code": "ERR_POLICY_DENIED",
  "message": "Approval required for critical transition.",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "retryable": false,
  "details": { "room_id": "room:photonic-pilot-01", "required_approval": true }
}
```

Standard-Fehlercodes: `ERR_VALIDATION` (400), `ERR_UNAUTHENTICATED` (401), `ERR_POLICY_DENIED` (403), `ERR_NOT_FOUND` (404), `ERR_STATE_CONFLICT` (409), `ERR_QUOTA_EXCEEDED` (429), `ERR_QUARANTINED` (423), `ERR_DEPENDENCY_UNAVAILABLE` (503).

## API-Contracts aller 14 Kernmodule

| ID | Modul | Basis-Endpunkte (Primärvertrag) | Request / Response (Kurzform) | Idempotenz & Fehlerverhalten |
| :--- | :--- | :--- | :--- | :--- |
| `MOD-01` | `GEOMETROPOLIS` | `POST /v2/resources`, `GET /v2/resources/{id}`, `GET /v2/graph/dependencies` | Req: `UniversalResourceV2` · Res: `201 {resource_id, revision}` / Graph `{nodes[], edges[]}` | `PUT` mit `If-Match: revision`; bei Konflikt `409 ERR_STATE_CONFLICT` |
| `MOD-02` | `SYMBOLMATRIX` | `POST /v2/schemas/validate`, `GET /v2/metadata/{id}` | Req: `{schema_id, payload}` · Res: `{valid, errors[]}` | Deterministisch/stateless; Ablehnung ohne Side-Effect (`400`) |
| `MOD-03` | `NAVI_ON_CORE` | `POST /v2/authorize`, `POST /v2/approvals`, `POST /v2/plans/execute` | Req: `{actor_id, resource_id, action, room_id, attestation_result}` · Res: `{decision, approval_required, scope_token?}` | **Fail-Closed**: bei Unklarheit oder Policy-Fehler immer `403` |
| `MOD-04` | `CROSS_LINE` | `POST /v2/adapters/{adapter}/ingest`, `GET /v2/adapters/health` | Req: Adapter-Payload · Res: `{event_id, normalized: true}` | Circuit Breaker je Adapter; Fehler landen in DLQ |
| `MOD-05` | `STELLARNET` | `GET /v2/network/links`, `POST /v2/network/routes/evaluate` | Req: `{src_id, dst_id, constraints}` · Res: `{paths[], latency_ms, overlay_node?}` | Nur Evaluierung/Steuerung; lokaler Offline-Betrieb zulässig |
| `MOD-06` | `DATA_LAKE_WELLENKERN` | `PUT /v2/objects/{sha256}`, `GET /v2/objects/{sha256}/meta` | Req: Binär-/JSON-Stream + `retention_policy` · Res: `{sha256, size_bytes, stored_at}` | Content-addressed (inherent idempotent); Hash-Mismatch → `400` |
| `MOD-07` | `STRINGLAYNE` | `POST /v2/queues/{stream}/publish`, `POST /v2/queues/{stream}/ack` | Req: `UniversalEventEnvelopeV2` · Res: `{accepted, checkpoint_id}` | `idempotency_key` dedupliziert; Backpressure → `429` |
| `MOD-08` | `ADR / HPC` | `POST /v2/jobs`, `GET /v2/jobs/{id}`, `POST /v2/jobs/{id}/cancel` | Req: `{resource_id, workload_ref, quota, timeout_s}` · Res: `{job_id, status, metrics}` | Container-Isolation, Timeout-Kill, Quotenprüfung (`429`) |
| `MOD-09` | `QUANTA_ORCHESTRA` | `POST /v2/energy/measurements`, `GET /v2/energy/summary` | Req: `{resource_id, watts, wh, method, measured_at}` · Res: `{wh_per_task, idle_watts}` | Nur Monitoring & Empfehlungen; keine direkte Hardware-Schaltung |
| `MOD-10` | `PIXEL_WELLEN_STRUKTUR` | `GET /v2/ui/topology`, `GET /v2/ui/streams` *(nur lesend)* | Res: Projektionsdaten für 2D/3D/WebXR-Ansichten | Vollständig entkoppelt; Ausfall blockiert keine Core-Dienste |
| `MOD-11` | `SYNKRONOS` | `POST /v2/workflows/{id}/advance`, `GET /v2/workflows/{id}` | Req: `{event_id, expected_step}` · Res: `{current_step, next_allowed[]}` | Strikte Zustandsübergänge + idempotentes Replay |
| `MOD-12` | `ECHOLOOP` | `POST /v2/telemetry/otlp`, `GET /v2/reports/efficiency` | Req: OTLP JSON/gRPC · Res: `{ingested_spans, dropped}` | Asynchroner Ringpuffer, Drop-Schutz statt Blockade |
| `MOD-13` | `BACKLINKS` | `POST /v2/audit/append`, `GET /v2/audit/trace/{trace_id}` | Req: Signiertes Audit-Objekt · Res: `{record_id, prev_hash, record_hash}` | Append-Only Hash-Kette; keine `DELETE`/`UPDATE`-Endpunkte (außer DSGVO-Shredding über Schlüsselvernichtung, vgl. `06_...`) |
| `MOD-14` | `CloneBots` | `POST /v2/agents/{agent}/tasks`, `GET /v2/agents/tasks/{id}` | Req: `{scope_token, repo_ref, branch, prompt_ref}` · Res: `{diff_ref, test_report_ref, status}` | Läuft nur in isoliertem Workspace/Branch; Merge erfordert Approval |

## Modul-Versionierung

Jedes Modul deklariert Semantic Versioning (`MAJOR.MINOR.PATCH`). Breaking Changes an API-Contracts erfordern einen parallelen `/v3`-Pfad und eine dokumentierte Migrationsfrist.
