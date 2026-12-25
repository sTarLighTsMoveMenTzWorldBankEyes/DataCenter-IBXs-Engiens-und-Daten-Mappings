# 07 · Resource Governance, Green Engineering & Roadmap (`v0.2`)

## 1. Resource Governance (Quoten, Prioritäten & Kapazitätsgrenzen)

Jede Ressource (`resource.v2.json`) deklariert verbindliche Betriebsgrenzen:
- **Quoten (`quotas`):** `max_concurrent_jobs`, `max_memory_mib`, `max_power_watts`, `priority_class` (`low`, `normal`, `high`, `critical`).
- **Overcommit-Regel:** Keine Zuweisung über 100 % der deklarierten Kapazität für `critical`- und `accelerator`-Ressourcen (`ERR_QUOTA_EXCEEDED`, HTTP `429`).
- **Preemption:** Jobs der Klasse `low` (z. B. optionale Re-Indizierung) dürfen zugunsten von `high`/`critical` pausiert und sauber an ihrem `checkpoint_id` fortgesetzt werden.

## 2. Green-KPIs & Messmethodik (`QUANTA_ORCHESTRA`)

Effizienzbehauptungen sind **nur mit dokumentierter Baseline und Messmethode** zulässig (`energy_profile.measurement_method`: `hardware-sensor`, `pdu-meter`, `vendor-datasheet` oder `unmeasured`):

| KPI | Einheit | Vergleichsbasis |
| :--- | :--- | :--- |
| `Energy per Task` | `Wh` | Gegen identische Workload-Ausführung auf Referenz-Baseline |
| `Idle Energy` | `W` | Messung im Leerlauf ohne aktive Jobs |
| `Compute Utilization` | `%` | Effektive Auslastung CPU / GPU / Beschleuniger-Modul |
| `Memory Efficiency` | `MiB / Task` | Peak- und Durchschnittsspeicherverbrauch |
| `Data per Task` | `MiB / Task` | Vermiedene redundante Transfers |
| `Latency (p50 / p95 / p99)` | `ms` | End-to-End inkl. Host↔Beschleuniger-Transfer |
| `Pipeline Reliability` | `%` | Erfolgreiche Durchläufe ohne DLQ-Abbruch |
| `CO₂e per Operation` | `gCO₂e` | Nur aus gemessenem `Wh` × dokumentiertem Strommix-Faktor berechnet |

## 3. Entwicklungs-Roadmap (7 Phasen) & MVP-Abnahmekriterien

| Phase | Fokus | Konkretes Ziel |
| :--- | :--- | :--- |
| **1** | Foundation & Registry | `GEOMETROPOLIS` + `SYMBOLMATRIX` mit `resource.v2.json` Validierung & Abhängigkeitsgraph |
| **2** | Data & Streamline | `DATA_LAKE_WELLENKERN` + `STRINGLAYNE` + 12-Stufen-Pipeline inkl. `DLQ` & `Checkpoint` |
| **3** | Agent & Coding | `CloneBots` in isolierten Workspaces + Test-/Security-Checks + `Human Approval` |
| **4** | Connectivity & NFC | `CROSS_LINE` + `STELLARNET` + NFC-Trigger + FIDO2/VC-Attestation + optionales Overlay/Exit-Node |
| **5** | Compute & Pilot-Modul | `ADR / HPC` + Einbindung des dedizierten photonischen Chip-Moduls (10-Wochen-Benchmarks) |
| **6** | Green Energy & Material | `QUANTA_ORCHESTRA` mit echter Sensormessung (`Wh/Task`, `Idle W`), Lastplanung, Materialpass |
| **7** | Application & Scaling | Web/Produkte, Medienpipelines, `PIXEL_WELLEN_STRUKTUR` (2D/3D/XR), dokumentierte Pilot-Domänen |

### Abnahmekriterien für den ersten lokalen MVP (Phasen 1–4)

- [ ] `schemas/resource.v2.json` und `schemas/event.v2.json` bestehen automatisierte Positiv- und Negativtests (inkl. Ablehnung unbekannter Felder via `additionalProperties: false`).
- [ ] `STOE`-Optimistic-Locking lehnt veraltete `expected_revision` mit `409 ERR_STATE_CONFLICT` ab und isoliert Konflikte bei `quarantine-on-conflict`.
- [ ] Ein NFC-Trigger mit gültiger kryptografischer Attestation startet eine isolierte Pipeline; ein unattestierter oder kopierter statischer Tag wird mit `403` abgewiesen.
- [ ] Ein absichtlich erzeugter transienter Fehler durchläuft `Retry → Backoff → Checkpoint → DLQ` ohne Datenverlust.
- [ ] Ein `CloneBot` erzeugt Ergebnisse ausschließlich in einem isolierten Branch; ein Merge ohne `approval_ref` ist gesperrt.
- [ ] Eigenständige `LICENSE` (`EUPL-1.2`) und gescannte Drittanbieter-Lizenzmatrix sind ergänzt.
