# 04 · Universal Streamline Specification (`v0.2`)

Verbindliches Event-Schema: **[schemas/event.v2.json](schemas/event.v2.json)**  
Validierbares Beispiel: **[schemas/examples/sample_event.json](schemas/examples/sample_event.json)**

## 1. Zwölf Pipeline-Stufen

`01_DISCOVER` → `02_INGEST` → `03_VALIDATE` → `04_NORMALIZE` → `05_ENRICH` → `06_CLASSIFY` → `07_AUTHORIZE` → `08_ROUTE` → `09_TRANSFORM` → `10_DISTRIBUTE` → `11_MONITOR` → `12_PRESERVE`

**Pflichtstufen für alle Teil-Pipelines:** `03_VALIDATE`, `07_AUTHORIZE`, `11_MONITOR`, `12_PRESERVE`.  
**Befehlskanal-Trennung:** Ereignisse mit `stream_type = "CONTROL_COMMAND"` laufen über eine dedizierte Queue mit höherer Signaturpflicht und blockieren niemals hinter Massen-Datenströmen (`MEDIA_STREAM`, `DATA_STREAM`).

## 2. Explizites OpenTelemetry-Mapping (`event.v2.json` → OTLP)

Das `event.v2.json`-Format ist kein natives OTLP-Protobuf-Objekt, sondern wird deterministisch auf OTLP abgebildet:

| `event.v2.json` Feld | OTLP Span / Log Feld | Hinweis |
| :--- | :--- | :--- |
| `otel.trace_id` | `traceId` (16 Bytes / 32 Hex) | Identisch zu W3C `traceparent` |
| `otel.span_id` | `spanId` (8 Bytes / 16 Hex) | Eindeutige Ausführungs-Spanne |
| `otel.parent_span_id` | `parentSpanId` | Verkettung über Stufen hinweg |
| `otel.trace_flags` | `flags` (1 Byte / 2 Hex) | `01` = sampled |
| `otel.service_name` | Resource Attribute `service.name` | z. B. `navi-on-core` |
| `otel.instrumentation_scope` | `scope.name` / `scope.version` | z. B. `neural-revolution.control/0.2.0` |
| `event_id` | Span Attribute `nr.event.id` | Korrelation zu `BACKLINKS` |
| `idempotency_key` | Span Attribute `nr.idempotency_key` | Deduplizierungs-Nachweis |
| `causation_id` | Span Link / Attribute `nr.causation_id` | Kausalkette über asynchrones Routing |
| `room_id` / `loop_id` | Span Attributes `nr.stoe.room_id`, `nr.stoe.loop_id` | STOE-Kontext |
| `stream_type` / `plane` | Span Attributes `nr.stream.type`, `nr.plane` | Trennung Data/Control/Resource |

## 3. Idempotenz, Kausalität & Failure Recovery

| Mechanismus | Verbindliche Regel |
| :--- | :--- |
| **Idempotenz** | Jeder Consumer speichert `(idempotency_key, result_ref)` für mindestens 24 h; doppelte Zustellung liefert das gespeicherte Ergebnis ohne erneute Ausführung. |
| **Kausalität** | Folgeereignisse setzen `causation_id` auf die `event_id` des Auslösers und behalten `correlation_id` über den gesamten Durchlauf. |
| **Retry & Backoff** | Nur bei `retryable: true` (`503`, `429`, transiente Netzwerkfehler). Exponential Backoff mit Jitter (z. B. `1s`, `4s`, `16s`), Standard `max_attempts = 3`. |
| **Checkpoints** | Mehrstufige Jobs schreiben nach jeder abgeschlossenen Stufe einen `checkpoint_id` (inkl. Output-SHA-256) in `STRINGLAYNE` / `DATA_LAKE_WELLENKERN`. |
| **Dead Letter Queue (DLQ)** | Nach Erschöpfung von `max_attempts` oder bei permanentem Fehler (`400`, `403`, Schema-Bruch) wird das Ereignis mit `delivery.dlq_reason` in `dlq.<stream_type>` isoliert und ein Alert an `ECHOLOOP` ausgelöst. |
| **Replay** | Manuelles/kontrolliertes Replay aus der DLQ erfolgt ausschließlich nach Fehlerbehebung, mit erneuter `07_AUTHORIZE`-Prüfung und unverändertem `correlation_id`. |
