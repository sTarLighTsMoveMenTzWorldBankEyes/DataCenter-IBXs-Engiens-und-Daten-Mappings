# 03 · Universal Resource Model (`v0.2`)

Verbindliches maschinenlesbares Schema: **[schemas/resource.v2.json](schemas/resource.v2.json)**  
Validierbares Beispiel: **[schemas/examples/sample_resource.json](schemas/examples/sample_resource.json)**

## Korrekturen gegenüber `v0.1`

1. **`additionalProperties: false`** auf allen Struktur- und Unterobjekten; freie Schlüssel-Wert-Metadaten sind nur noch als flache Primitiven in `extensions` zulässig.
2. **Typisierte Einheiten für `capacity` und `utilization`:** Jede Messung folgt `{ "value": <number >= 0>, "unit": <enum>, "measured_at": <date-time?> }` (`count`, `vcpu`, `MiB`, `GiB`, `TiB`, `Mbps`, `Gbps`, `W`, `kW`, `Wh`, `ms`, `us`, `OPS`, `GOPS`, `pct`).
3. **Verbindliche `quotas`** (`max_concurrent_jobs`, `max_memory_mib`, `max_power_watts`, `priority_class`).
4. **Unterscheidung Integrität vs. Herkunft in `provenance`:**
   - `verification_level: "hash-only"` → nur SHA-256-Prüfsumme vorhanden.
   - `verification_level: "signed-artifact"` → zusätzlich `signature_ref` und `signer_id`.
   - `verification_level: "slsa-attested"` → zusätzlich verifizierte Build-Provenance & `sbom_ref`.
5. **Verbindliche `retention_policy`** (`data_class`, `retention_days`, `deletion_mode`, `legal_basis`).
6. **STOE-Statusfeld `stoe_state`** (`registered`, `active`, `idle`, `suspended`, `quarantined`, `retired`) getrennt vom technischen Erreichbarkeitsstatus `status` (`online`, `degraded`, `offline`, `maintenance`, `planned`).

## Identitätsformat (URN)

`urn:nr:<category>:<subtype>:<unique-id>`

Beispiele:
- `urn:nr:accelerator:photonic-module:pilot-01`
- `urn:nr:nfc-tag:trigger:proj-01`
- `urn:nr:compute:baremetal-host:eu-slot-01`
- `urn:nr:agent:coder:01`
- `urn:nr:service:auth-verifier:01`
