# 06 · Security, Trust, Build Provenance, Data Retention & Licensing (`v0.2`)

## 1. Zero Trust & verifizierbare Attestation

- Grundlage: Prinzipien der **NIST Zero Trust Architecture (SP 800-207)** und optionale identitätsbezogene Nachweise nach **W3C Verifiable Credentials Data Model 2.0**.
- **Kein pauschales `device_attested: true`:** Jede sicherheitsrelevante Anfrage **MUST** ein überprüfbares `attestation_result` übergeben:
  - `status`: `verified | failed | unverified | not-required`
  - `method`: `fido2-webauthn | tpm2-quote | w3c-vc-vp | mtls-cert | none`
  - `verifier_id`, `verified_at_utc`, `evidence_ref` (`sha256:...`)
- **NFC-Rolle:** Ein passiver Standard-NFC-Tag dient ausschließlich als Trigger/Objektkennung. Geschützte Zugänge erfordern kryptografische Prüfung (z. B. FIDO2/WebAuthn-Chip, Secure Element, mTLS) – optional kombiniert mit selbstbetriebenem Overlay-/Exit-Node-Routing (`WireGuard` / `Headscale`) auf realer, stromversorgter Hardware.

## 2. Build Provenance, Signaturen & SBOM

Ein SHA-256-Hash prüft ausschließlich die **Integrität** gegenüber einem Referenzwert. Für **Herkunftsverifikation** gelten gestufte Nachweisniveaus (`provenance.verification_level`):

| Stufe | Anforderung | Werkzeuge (Beispiel) |
| :--- | :--- | :--- |
| `hash-only` | SHA-256-Manifest aller Artefakte | `sha256sum`, `SHA256SUMS.txt` |
| `signed-artifact` | Zusätzlich digitale Signatur (`signature_ref`, `signer_id`) | `Sigstore / cosign`, `GPG`, `SSH signing` |
| `slsa-attested` | Zusätzlich reproduzierbares Build-Rezept + in-toto/SLSA-Attestation + SBOM | `SPDX 2.3` oder `CycloneDX`, `SLSA` Provenance |

## 3. Data Retention & DSGVO-Löschregeln

| Datenklasse (`data_class`) | Standard-Aufbewahrung | Löschmodus (`deletion_mode`) | Hinweis |
| :--- | :--- | :--- | :--- |
| `ephemeral` | `0–7 Tage` | `auto-expire` | Caches, temporäre Agenten-Workspaces |
| `operational-telemetry` | `30–90 Tage` | `auto-expire` | OpenTelemetry-Metriken & Logs (aggregiert danach anonym) |
| `personal-gdpr` | Nach Zweckbindung (Minimum) | `crypto-shred` / `secure-erase` | **DSGVO Art. 17:** Im Append-Only-Audit nur pseudonymisierte IDs; personenbezogene Payloads per Schlüsselvernichtung löschbar |
| `audit-log` | `365–1825 Tage` | `archive-immutable` | Keine Klartext-PII, nur Pseudonyme & Hash-Ketten |
| `public-open-science` | `3650 Tage+` | `archive-immutable` | Nur nach expliziter Prüfung auf Freiheit von PII & Secrets |

## 4. Lizenz-Compliance & Drittanbieter-Lizenzmatrix (Repo-Prüfbefund)

**Aktueller Prüfbefund am Referenz-Repository (`792ba2496de64d0a90a1242112d0e42b67865f6f`, Tag `v2.4.0`):**
- Vorhanden: `LICENCE-REFERENCES.md`, `licence_references.json` (Verweis auf `EUPL-1.2`).
- **Noch fehlend (offener ToDo-Punkt vor EU-Einreichung/Release):**
  1. Eigenständige **`LICENSE`**-Datei mit dem offiziellen **EUPL-1.2-Volltext** im Root-Verzeichnis des Repositories.
  2. Geprüfte **`NOTICE`**- und **Drittanbieter-Lizenzmatrix** für alle eingebetteten Archive/Quellpakete.

### Vorlage: Drittanbieter-Lizenzmatrix (im Repository zu verifizieren)

| Paket / Archiv im Repo | Vorgesehene Prüfung | SPDX-Lizenz | EUPL-1.2-Kompatibilität | Status |
| :--- | :--- | :--- | :--- | :--- |
| Eigene Texte & `api-masterbook/` | Urheberrecht / Lizenzheader prüfen | `EUPL-1.2` | nativ | `OFFEN: LICENSE-Datei ergänzen` |
| `ironic-26.1.6.tar.gz` | OpenStack-Lizenzdatei prüfen | `[zu prüfen, i. d. R. Apache-2.0]` | zu verifizieren | `OFFEN` |
| `rails-main.zip` | `MIT-LICENSE` im Archiv prüfen | `[zu prüfen, i. d. R. MIT]` | zu verifizieren | `OFFEN` |
| `tauri-dev.zip` | `LICENSE_MIT` / `LICENSE_APACHE-2.0` prüfen | `[zu prüfen]` | zu verifizieren | `OFFEN` |
| Weitere ZIP-Archive (`curly-engine`, `federalregister-web`, `Global-Data-Center-Map`, …) | Jedes Archiv einzeln scannen (`scancode` / `REUSE`) | `[zu prüfen]` | zu verifizieren | `OFFEN` |

*(Hinweis: Keine Annahmen über Drittlizenzen als „geprüft“ deklarieren, bevor das jeweilige Archiv automatisiert gescannt wurde.)*
