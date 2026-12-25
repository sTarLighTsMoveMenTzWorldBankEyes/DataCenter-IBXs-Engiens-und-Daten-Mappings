# NEURAL REVOLUTION v0.2 – Documentation Tree

1. **Referenz-Repository (Git):** https://github.com/sTarLighTsMoveMenTzWorldBankEyes/DataCenter-IBXs-Engiens-und-Daten-Mappings.git
2. **Titel:** Universal Resource & Data Orchestration  
3. **Leitprinzip:** *Steady Forward – 3 Steps Green (`ACTIVATE · SUMMON · BIND`), 3 Steps Evergreen (`BUILD · REFLECT · IMMORTALIZE`)*  
4. **Version:** `0.2.0` · **Stand:** 25. Dezember 2026  
5. **Lizenzrahmen:** `EUPL-1.2` *(eigenständige Lizenzdatei & Drittanbieter-Lizenzmatrix im Quell-Repo noch zu ergänzen – siehe `06_SECURITY_TRUST_AND_LICENSING.md`)*

## Dokumentenbaum

| Nr. | Datei | Inhalt |
| :--- | :--- | :--- |
| 00 | [README.md](README.md) | Übersicht, Referenzprüfung, Änderungsprotokoll `v0.1 → v0.2` |
| 01 | [01_MASTER_ARCHITECTURE.md](01_MASTER_ARCHITECTURE.md) | Systemarchitektur, Schichten/Planes, Rollentrennung inkl. STOE-1.0, Konformitätsumfang |
| 02 | [02_CORE_MODULE_SPECIFICATIONS.md](02_CORE_MODULE_SPECIFICATIONS.md) | API-Contracts (Request/Response, Fehlercodes, Idempotenz, Isolation) für `MOD-01`..`MOD-14` |
| 03 | [03_UNIVERSAL_RESOURCE_MODEL.md](03_UNIVERSAL_RESOURCE_MODEL.md) | Strenges Ressourcenmodell (`capacity`/`utilization` mit Einheiten, Quoten, Provenance, Retention) |
| 04 | [04_UNIVERSAL_STREAMLINE_SPEC.md](04_UNIVERSAL_STREAMLINE_SPEC.md) | 12-Stufen-Pipeline, OpenTelemetry-Mapping, Retry/Checkpoint/DLQ/Replay |
| 05 | [05_STOE_AND_AGENT_ORCHESTRATION.md](05_STOE_AND_AGENT_ORCHESTRATION.md) | STOE-1.0-Integration (`Rooms`, `States`, `Transitions`, `Conflicts`, `Loops`, `Bridges`, `Quarantine`), Agentenverträge |
| 06 | [06_SECURITY_TRUST_AND_LICENSING.md](06_SECURITY_TRUST_AND_LICENSING.md) | Zero Trust, NFC & verifizierbare Attestation, Build Provenance/SBOM, DSGVO-Retention, Lizenzmatrix |
| 07 | [07_RESOURCE_GREEN_AND_ROADMAP.md](07_RESOURCE_GREEN_AND_ROADMAP.md) | Resource Governance, Green-KPIs, 7-Phasen-Roadmap & MVP-Abnahmekriterien |
| S1 | [schemas/resource.v2.json](schemas/resource.v2.json) | Strenges JSON Schema Draft 2020-12 (`additionalProperties: false`) |
| S2 | [schemas/event.v2.json](schemas/event.v2.json) | Strenges Event-Envelope JSON Schema Draft 2020-12 |
| E1 | [schemas/examples/sample_resource.json](schemas/examples/sample_resource.json) | Validierbares Beispiel eines Ressourcen-Deskriptors |
| E2 | [schemas/examples/sample_event.json](schemas/examples/sample_event.json) | Validierbares Beispiel eines Ereignisses |
| A1 | [eu-application/Bewerbung_EU_DG_RTD_Chipmodul_3000z.txt](eu-application/Bewerbung_EU_DG_RTD_Chipmodul_3000z.txt) | EU-DG-R&I-Kurzantrag (< 3.000 Zeichen, Telefonnummer für öffentliches Repo Platzhalter) |

## Unabhängige Referenzprüfung (Stand 25.12.2026)

| Referenz | Status | Nachweis |
| :--- | :--- | :--- |
| GitHub-Repository `DataCenter-IBXs-Engiens-und-Daten-Mappings` | **VERIFIZIERT (öffentlich)** | https://github.com/sTarLighTsMoveMenTzWorldBankEyes/DataCenter-IBXs-Engiens-und-Daten-Mappings.git (`git clone` / `git ls-remote` erfolgreich) |
| `HEAD` / `refs/heads/main` Commit | **VERIFIZIERT** | `792ba2496de64d0a90a1242112d0e42b67865f6f` (`Add machine-readable licence references manifest`, 27.11.2026) |
| Git-Tag `refs/tags/v2.4.0` | **VERIFIZIERT** | `9d5530d70c5706d4c9fc61f4e441bb63960a255e` (abgerufen über `git ls-remote --tags`) |
| `STOE-1.0` Spezifikation im Repo | **VERIFIZIERT** | Enthalten in `README.md` ab Zeile 2971 (`MUST`/`MUST NOT`/`SHOULD`/`MAY`, 24 Kernbegriffe) |
| Eigenständige `LICENSE` (`EUPL-1.2` Volltext) im Repo-Root | **NICHT VORHANDEN (TODO)** | Nur `LICENCE-REFERENCES.md` und `licence_references.json` vorhanden |
| Drittanbieter-Lizenzmatrix (für enthaltene ZIP/TAR-Archive) | **NICHT VORHANDEN (TODO)** | Siehe Template in `06_SECURITY_TRUST_AND_LICENSING.md` |
| Externe Archiv-IDs (Zenodo DOIs, Software Heritage Snapshot) | **DOKUMENTIERT (API-Re-Check offen)** | Enthalten in lokaler `DOI Adresses - Archive Deployments.txt` & `api-masterbook/` |

## Wichtigste Änderungen von `v0.1` auf `v0.2`

1. **STOE-1.0** als übergreifende Zustands- und Transformationsschicht integriert (keine zusätzliche überflüssige Engine).
2. **Strenge JSON-Schemas** (`additionalProperties: false`, typisierte Einheiten für `capacity`/`utilization`, `quotas`, `retention_policy`).
3. **Event-Envelope v2** mit `schema_version`, `idempotency_key`, `causation_id`, `correlation_id`, explizitem `otel`-Mapping und strukturiertem `attestation_result` (kein pauschales `device_attested: true`).
4. **API-Contracts** für alle 14 Module (`MOD-01`..`MOD-14`).
5. **Failure Recovery** (Retry, Backoff, Checkpoints, Dead Letter Queue, Replay).
6. **Build Provenance & Lizenz-Compliance** (SHA-256 vs. Signatur/SLSA getrennt, SBOM, fehlende `LICENSE`-Datei als konkreter ToDo-Punkt benannt).
7. **Data Retention & DSGVO-Löschregeln** als Pflichtfeld in `resource.v2.json`.
