# 01 · Master Architecture (`v0.2`)

## 1. Physikalisch-Technische Invarianten

1. **Trigger vs. aktive Verarbeitung:** Passive NFC-Tags besitzen keine Batterie, werden jedoch kurzzeitig induktiv durch ein aktives Lesegerät mit eigener Stromversorgung, CPU und Speicher versorgt. Sie dienen als Einstiegs-/Identifikations-Trigger, nicht als Rechner oder Energiequelle.
2. **Energieerhaltung:** Software, Metadaten und Orchestrierung erzeugen keine Energie oder Materie. Messbare Einsparungen entstehen durch Vermeidung von Leerlauf, redundanter Übertragung, Überdimensionierung und durch bedarfsgerechtes Scheduling.
3. **Data Plane ≠ Control Plane ≠ Resource Plane:** Telemetrie/Dateien (`data`), Steuerungs-/Freigabebefehle (`control`) und Kapazitäts-/Energiegrenzen (`resource`) werden technisch und berechtigungstechnisch getrennt geführt.
4. **Quellsystem-Unveränderlichkeit & Human Governance:** Originalquellen bleiben unverändert; kritische Zustandsübergänge, Veröffentlichungen und reale Geräteaktionen bleiben bis zu einer expliziten, scope-gebundenen `Approval` gesperrt.
5. **Integrität ≠ Herkunftsbeweis:** Ein SHA-256-Hash beweist nur Gleichheit zu einem bekannten Referenzwert; erst digitale Signaturen, SBOMs und Attestationen belegen Herkunft und Vertrauenswürdigkeit.

## 2. Klare Rollentrennung (inkl. STOE-1.0)

Anstelle einer weiteren isolierten Engine fungiert **STOE-1.0** (*State-/Transformation-Oriented Engine*, vgl. `README.md` Zeile 2971 ff. im Referenz-Repository) als **übergreifende Zustands- und Transformationssemantik**:

| Schicht / Modul | Leitfrage | Verantwortung |
| :--- | :--- | :--- |
| **`NAVI_ON_CORE` (`MOD-03`)** | *Was darf geschehen?* | Policy-Auswertung, Autorisierung, Capability-Prüfung, Approval-Gates |
| **`SYNKRONOS` (`MOD-11`)** | *Wann und in welcher Reihenfolge?* | Zeitstempel, Abhängigkeitsreihenfolge, Sync-Punkte, Idempotenz |
| **`STOE` (Querschnittsschicht)** | *In welchem Zustand ist das System und wie ändert er sich?* | `Rooms`, `States`, `Transitions`, `Conflicts`, `Loops`, `Bridges`, `Quarantine` |
| **`BACKLINKS` (`MOD-13`)** | *Woher kommt die Veränderung?* | Append-Only-Audit-Records, Provenance, Diff- und Versionshistorie |
| **`ECHOLOOP` (`MOD-12`)** | *Wie hat sich der Prozess verhalten?* | OpenTelemetry-Signale (`Traces`, `Metrics`, `Logs`), Qualitäts- und Effizienzauswertung |

## 3. Schichtenmodell

```mermaid
flowchart TB
    G["01 · Governance, Intent & Human Approval"]
    T["02 · Trigger & Access (NFC/QR, APIs, Webhooks, Sensoren)"]
    R["03 · Universal Resource Registry (GEOMETROPOLIS + SYMBOLMATRIX)"]
    S["Querschnitt: STOE-1.0 (Rooms · States · Transitions · Bridges · Quarantine)"]
    O["04 · Orchestration (NAVI_ON_CORE + SYNKRONOS + CloneBots)"]
    P5A["05A · Data Plane (DATA_LAKE_WELLENKERN + STRINGLAYNE)"]
    P5B["05B · Compute / Resource Plane (ADR/HPC + Photonisches Chip-Modul)"]
    P5C["05C · Network Plane (STELLARNET + CROSS_LINE + Overlay/Exit Nodes)"]
    P5D["05D · Energy & Material (QUANTA_ORCHESTRA)"]
    UI["06 · Apps, Geräte, PIXEL_WELLEN_STRUKTUR (2D/3D/XR)"]
    OBS["07 · Zero Trust, OpenTelemetry, ECHOLOOP, BACKLINKS"]

    G --> T --> R --> O
    O <--> S
    O --> P5A & P5B & P5C & P5D
    P5A & P5B & P5C & P5D --> UI --> OBS
    OBS --> R & O
```

## 4. Konformitätsumfang (gemäß STOE-1.0)

Konformität wird niemals pauschal („STOE-kompatibel“) angegeben, sondern immer als Tupel:

`Konformität = (Spezifikationsversion, Scope/Raum, Funktionsprofil)`

Beispiel für den MVP: `(v0.2.0 / STOE-1.0, room:photonic-pilot-01, [room-core, state-optimistic-lock, audit-append-only, approval-gate])`.
