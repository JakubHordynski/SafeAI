<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/header-light.svg">
  <img alt="Safe AI — Local Data Security and Incident Triage Console" src="docs/assets/header-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://sites.google.com/student.pwr.edu.pl/safeai"><strong>Project Page (Google Sites)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://sites.google.com/student.pwr.edu.pl/safeai/safe-ai"><strong>Launch Online Demo</strong></a>
  <br />
  <a href="#2-system-architecture-and-air-gap-boundary">Architecture</a>
  &nbsp;&middot;&nbsp;
  <a href="#3-anonymization-and-risk-analysis-engine">Anonymization</a>
  &nbsp;&middot;&nbsp;
  <a href="#4-incident-triage-engine">Incident Triage</a>
  &nbsp;&middot;&nbsp;
  <a href="#5-zero-pii-cryptographic-audit-ledger">Zero-PII Audit</a>
  &nbsp;&middot;&nbsp;
  <a href="#6-threat-model-and-audit-verification">Threat Model</a>
  &nbsp;&middot;&nbsp;
  <a href="#8-online-demo-and-air-gap-deployment">Demo &amp; Air-Gap</a>
  &nbsp;&middot;&nbsp;
  <a href="#10-license-and-copyright">License</a>
</p>

---

**Safe AI** is a proprietary, self-contained, single-file browser console (*single-file HTML, zero dependencies*) engineered for environments with strict privacy, confidentiality, and regulatory compliance requirements. Every stage of processing — from binary extraction of PDF/Office documents, deterministic anonymization prior to interacting with external Large Language Models (LLMs), and multi-regime cybersecurity incident classification, to cryptographic audit logging and native PDF 1.4 report generation — executes exclusively inside the volatile RAM of the user's device.

> [!IMPORTANT]
> **Technical guarantee, not a policy claim:** the application enforces a strict browser-level `Content-Security-Policy: default-src 'none'; connect-src 'none'; object-src 'none'; form-action 'none'` header and performs zero writes to `localStorage`, `sessionStorage`, `IndexedDB`, or cookies. In its licensed distribution, it operates fully offline (`file://`), with no backend, no external libraries, and without introducing a new data processor under the GDPR.

> [!CAUTION]
> **Proprietary Software (*All Rights Reserved*):** This repository serves exclusively as public technical documentation and a project showcase. The application source code is maintained in a private repository. Copying, modifying, distributing, or deploying the software or its documentation without prior explicit written permission from the author is prohibited. See [`LICENSE`](./LICENSE) and [Section 10. License and Copyright](#10-license-and-copyright) for full terms.

---

## 1. Market and Regulatory Context (2025–2026)

Safe AI addresses the simultaneous convergence of three pressures across Poland and the European Union: unmanaged generative AI adoption (*Shadow AI*), a sharp surge in ransomware attacks, and the overlap of four strict legal frameworks (**GDPR, DORA, NIS2/KSC, and the EU AI Act**).

| Domain | Verified Metric (2025–2026) | Operational Implication | Source |
| :--- | :--- | :--- | :--- |
| **Breach Costs & Shadow AI** | **$4.99M** avg. breach cost (+12% YoY); **43%** of incidents involve Shadow AI; **68%** of organizations lack AI governance policies | Blanket AI bans push employees onto personal accounts without a DPA | *IBM Cost of a Data Breach 2026* |
| **Sensitive Data in Prompts** | **39.7%** of data transfers to AI tools contain sensitive or regulated information | Requires local redaction *before* pasting content into any external LLM | *Cyberhaven AI Risk Report 2026* |
| **Cyberattack Volume (Poland)** | **260,783** unique incidents (+152% YoY); **179** confirmed ransomware attacks | Extreme time pressure during the initial hours of an attack in hospitals, municipalities, and SMEs | *CERT Polska Annual Report 2025* |
| **GDPR Enforcement (Poland)** | **64.4M PLN** in fines (+363% YoY); **22,435** reported personal data breaches (+51% YoY) | High financial exposure for late, incomplete, or inconsistent Art. 33–34 notifications | *UODO Annual Summary 2025* |
| **Staffing & Budget Gap** | **72%** of Polish schools lack a dedicated IT specialist; enterprise DLP costs **$42–60/user/month** | Urgent need for a *zero-infrastructure, zero-IT, BYOD-ready* tool | *“Digital School 2026” Report* |

### Core Operational Challenges Addressed
1. **No safe bridge between sensitive documents and LLMs:** Staff routinely paste contracts, medical records, HR files, and IT configurations into cloud AI chats because they lack a frictionless, reversible client-side redaction layer.
2. **Decision paralysis during the golden hours of an incident:** Teams without a dedicated GRC/SOC function struggle to resolve regulatory collisions (e.g., DORA *lex specialis* superseding NIS2, or tracking the technical $T_0$ clock separately from $T_{0,\text{GDPR}}$) and produce defensible ENISA risk assessments under tight statutory deadlines.
3. **Supply-chain and sub-processor overhead:** Deploying conventional SaaS DLP tools demands lengthy vendor security audits, Data Processing Agreements (DPAs), MDM endpoint agents, and recurring per-seat licensing fees.

---

## 2. System Architecture and Air-Gap Boundary

Rather than relying on a traditional client–server stack, the entire system — binary format parsers, deterministic redaction engine, legal collision logic, RFC 6234 cryptography, and native PDF 1.4 generator — is built with zero external dependencies and compiled into a single HTML artifact. This architecture:
- eliminates third-party package and CDN supply-chain attack vectors,
- allows auditors to verify the integrity of the entire application via a single **SHA-256** checksum,
- requires no application server, database, installer, or OS administrator privileges,
- supports immediate deployment on physically air-gapped workstations.

```mermaid
flowchart TB
    subgraph HOST ["User Device — Isolated Execution Boundary (CSP connect-src 'none')"]
        direction TB
        IN["Source Document<br/>PDF · DOCX · XLSX · PPTX · ODT · RTF · EML · CSV · ZIP"]
        
        subgraph RAM ["Volatile RAM Only (0 Disk / Browser Storage Writes)"]
            direction TB
            MAGIC["Magic Bytes Detector + UTF-8 / UTF-16 / Win-1250 / ISO-8859-2 Decoder<br/>Pure-JS Binary Parsers (Anti-PDF-Bomb & Anti-ZIP-Bomb Limits)"]
            
            subgraph M1 ["Module 1 — Anonymization & Risk Analysis"]
                GUARD["Deterministic O(N) Engine<br/>Occupancy Bitmap · ~40 Categories · 13 Validators"]
                RISK["Confidentiality Classifier + EU AI Act / GDPR Analyzer<br/>Contextual Negation Detection (80-char Lookback Window)"]
                VAULT["Token Vault + HIL Correction<br/>1:1 Mapping (Hidden in @media print)"]
            end

            subgraph M2 ["Module 2 — Incident Triage"]
                TRIAGE["Multi-Regime Engine (6 Jurisdictions · 5 Entity Profiles)<br/>T0 / T0_GDPR Clocks · DORA Lex Specialis · ENISA"]
                DRAFTS["6 Zero-PII Notification Drafts<br/>CSIRT 24h/72h · DORA/KNF · DPA/UODO · Art. 34 · RCA"]
            end

            subgraph M3 ["Module 3 — Zero-PII Cryptographic Audit Ledger"]
                LEDGER["Audit Queue (auditQueue) + Canonical JSON<br/>SHA-256 Chain / Optional HMAC-SHA256 Signing"]
                EXPORT["Exporters: JSON · CSV (Anti-Formula Injection) · Native PDF 1.4"]
            end

            REID["Local Re-ID Module<br/>Restores Originals Exclusively in RAM"]
        end

        PURGE["purgeAllVolatileRam()<br/>Two-Stage Structure Zeroing + Fresh CSPRNG Seed"]
    end

    LLM["External LLM<br/>(ChatGPT · Claude · Gemini)"]

    IN --> MAGIC --> GUARD
    GUARD --> RISK
    GUARD --> VAULT
    GUARD -. "metadata & SHA-256 prefixes only" .-> LEDGER
    M1 -- "PII-free escalation" --> TRIAGE
    TRIAGE --> DRAFTS
    TRIAGE -. "metadata & ENISA score only" .-> LEDGER
    LEDGER --> EXPORT

    GUARD == "Anonymized Prompt<br/>[PERSON_1], [PESEL_1]" ==> LLM
    LLM == "Tokenized Response" ==> REID
    VAULT -. "local map" .-> REID
    PURGE -. "irreversible wipe" .-> RAM
```

### Separation of Online Demo vs. Licensed Artifact
- **Online Demo (Google Sites):** Designed for functional evaluation, running the 20 built-in training scenarios, and verifying zero network egress in `DevTools`. To protect intellectual property, the embedded online build is minified and obfuscated.
- **Licensed Air-Gap Build:** A standalone `SafeAI.html` artifact delivered to authorized organizations together with its official SHA-256 checksum; independent review of the readable source code is available under a separate commercial license or NDA.

---

## 3. Anonymization and Risk Analysis Engine

### In-Memory Redaction Example (Including Hidden PDF Metadata)

The `diff` below demonstrates deterministic local transformation prior to submitting text to an external LLM — including Polish grammatical case declensions (`Jan Kowalski` / `Jana Kowalskiego`), PESEL checksum validation, and extraction of hidden links embedded in PDF `/URI` annotation layers:

```diff
- Patient: Jan Kowalski (record of Jana Kowalskiego), PESEL 85041201234
- Diagnosis: ICD-10: F32.1 | Refund account: PL61109010140000071219812874
- Contact: +48 601 222 333 | Link hidden in PDF annotation (/URI): mailto:jan.kowalski@company.pl
+ Patient: [PERSON_1] (record of [PERSON_1]), PESEL [PESEL_1]
+ Diagnosis: [HEALTH_ART9_1] | Refund account: [IBAN_1]
+ Contact: [PHONE_1] | Link hidden in PDF annotation (/URI): [EMAIL_1]
```

Once the external LLM returns its output, the user pastes the response into the local **Re-Identification (Re-ID)** tab. Tokens (`[PERSON_1]`, `[IBAN_1]`, etc.) are mapped back to their original values directly from the in-memory Token Vault without any further network interaction.

### Core Engineering Mechanisms (Module 1)

- **Linear-Time $O(N)$ Overlap Resolution:** Overlapping detections (e.g., a phone number nested inside a longer account identifier or an arbitrary digit sequence resembling a national ID) are resolved deterministically using a character-occupancy bitmap ordered by category priority and match length.
- **Industry Presets & Human-in-the-Loop (HIL) Controls:**
  - **4 Operational Presets:** *Standard*, *Maximum*, *HR & Healthcare*, and *IT/DevOps*.
  - **3 Redaction Modes:** reversible 1:1 tokens (for LLM workflows and Re-ID), permanent block redaction, and partial masking.
  - **CSV/TSV Column Inspector:** structured tabular parsing enabling one-click masking of entire columns.
  - **Manual Vault Overrides:** operators can manually add missed phrases or dismiss false positives; every manual adjustment records a consolidated HIL correction entry in the cryptographic audit ledger without storing raw PII.
- **Confidentiality Classifier & EU AI Act / GDPR Analyzer with Contextual Negation:**
  - Automatically flags potential indicators of **EU AI Act Art. 5** prohibited practices, **Annex III** high-risk AI systems, and **GDPR Art. 8–10** special category / criminal offense data.
  - Inspects a lookback window of up to **80 characters** within the active clause for negation constructs (e.g., *"we do not use"*, *"prohibited"*, *"nie stosujemy"*, *"zakazujemy"*), eliminating false positives when scanning compliance policies and internal regulations.
- **Custom Organizational Rules with Anti-ReDoS Defense:** Supports up to **50 custom phrases or regular expressions** (`/regex/`) and up to **80 whitelist exceptions**. Every user regex undergoes static safety validation (`isSafeUserRegex` — rejecting nested quantifiers and catastrophic backtracking patterns) and is bound by a hard **80 ms per-rule execution cap**.

<details>
<summary><strong>Technical Specification: 13 Mathematical Validators and ~40 Data Categories</strong></summary>

<br/>

| Group | Detected Entities & Verification Mechanism |
| :--- | :--- |
| **Checksum-Validated Identifiers (13 Validators)** | Polish PESEL (weights + embedded birth date validation 1800–2299), NIP / EU VAT (Mod-11), REGON (9 and 14 digits), Polish National ID cards, IBAN / 26-digit Polish NRB (Mod-97), payment cards (Luhn algorithm, 13–19 digits), IPv4 / IPv6 (filtering out `HH:MM:SS` timestamps and software version numbers), VIN (ISO 3779), US SSN, IMEI (Luhn), Polish Land & Mortgage Register numbers (KW), GPS coordinates. |
| **Healthcare & Medical Data (GDPR Art. 9)** | ICD-10 / ICD-11 diagnostic codes, Polish e-prescription, e-referral, and e-ZLA sick-leave identifiers, NFZ, EHIC (EKUZ), medical license (PWZ), MRN, blood types. |
| **IT & DevOps Secrets** | PEM / PGP / SSH private key blocks, database connection strings (`postgres://`, `mongodb+srv://`, `mysql://`, `redis://`, etc.), JWT tokens, API keys (OpenAI, Anthropic, Stripe, AWS, GitHub, Slack, etc.), `Authorization` headers, `.env` entries, passwords, PIN / CVV / OTP codes. |
| **Personal & Organizational Entities** | Polish, Ukrainian, and international name dictionaries with automatic Polish grammatical case declension generation, academic/professional titles, uppercase handling, inverted name order, and extensive *stopwords* lists; street addresses (PL/US/UK/DE/FR), legal entities with corporate suffixes, court/contract case numbers, SWIFT/BIC codes, cryptocurrency wallet addresses. |

</details>

<details>
<summary><strong>Technical Specification: Custom Pure-JS Binary Parsers (Zero Dependencies)</strong></summary>

<br/>

All uploaded files (global intake cap: **15 MB / 250,000 characters**) are identified via binary file signatures (*magic bytes* such as `%PDF`, `PK`, `{\rtf`, `OLE2`) rather than file extensions alone, paired with automatic character encoding detection (UTF-8/UTF-16 BOM, strict UTF-8, Windows-1250, ISO-8859-2).

- **Pure-JS PDF 1.5+ Parser:** Supports indirect objects and `/ObjStm` object streams, filter pipelines (`FlateDecode` via a custom RFC 1951 Inflate implementation, `ASCIIHex`, `ASCII85`, `RunLength`, `LZW`, PNG/TIFF predictors), `/ToUnicode` CMap tables, full Adobe Glyph List mapping (Polish diacritics and ligatures), and 2D text transformation matrices (`ctm`, `tm`, `tlm`, nested Form XObjects — eliminating *faux-bold* duplication and merged-word artifacts).
  - **Hidden Link Extraction:** Reads `/URI` annotation layers (e.g., `mailto:` links, LinkedIn/GitHub profiles embedded behind icons in resumes).
  - **Resource Hardening:** Enforces strict anti-PDF-bomb limits (max **25,000 objects**, **500 pages**, **32 MB decompression buffer**) and explicit diagnostics for encrypted PDFs (`/Encrypt`) and image-only scans lacking a text layer.
- **Office Suite & Archive Parsers (Custom ZIP Reader):** Enforces anti-ZIP-bomb limits (max **2,000 entries**, **20 MB/file**, **30 MB total extracted**). Supports `DOCX` (body text, tables, headers, footers, footnotes, comments, and external `.rels` links), `XLSX` (worksheets, `sharedStrings`, TSV serialization), `PPTX` (slides + speaker notes), `ODT`/`ODS`/`ODP`, `EPUB`, and `ZIP` archives.
- **Email, Plain Text & Legacy Formats:** `EML` (RFC 2047 headers, MIME Base64 / Quoted-Printable), `RTF` (Windows-1250 Polish character decoding), `HTML`/`XHTML` (stripping `<script>`, `<style>`, `<svg>`), `CSV`, `TSV`, `JSON`, `XML`, `YAML`, `MD`, `LOG`, `INI`/`CFG`, `SQL`, `ICS`, `VCF`, plus fallback UTF-16LE extraction for legacy binary `DOC`/`XLS` files with an explicit diagnostic warning.

</details>

---

## 4. Incident Triage Engine

Module 2 brings structure to statutory timelines and overlapping legal obligations during the first hours following a security incident or personal data breach. It supports **6 jurisdictions** (Poland, EU General, Germany, France, Ireland, Netherlands) and **5 entity profiles** (NIS2/KSC Essential Entity, NIS2/KSC Important Entity, DORA Financial Entity, Public Administration, Commercial GDPR Controller).

### Regulatory Collision and SLA Decision Graph

```mermaid
flowchart LR
    INC["Incident Detected<br/>Dual Independent Clocks:<br/>T0 (Technical) vs T0_GDPR (Data)"] --> SEC{"Entity Profile"}

    SEC -- "Financial Sector" --> DORA["DORA (effective Jan 17, 2025)<br/>Lex specialis supersedes NIS2<br/>KNF/NCA: 4h → +72h → +1 mo."]
    SEC -- "Essential / Important<br/>(hospital, municipality, utility)" --> NIS2["NIS2 / KSC (PL: Apr 3, 2026)<br/>CSIRT NASK/GOV/MON (S46)<br/>24h → 72h → +1 mo."]
    SEC -- "Any Controller" --> GDPR{"Personal Data<br/>Breach?"}

    GDPR -- "Yes" --> ENISA["ENISA (2013) Calculator<br/>+ Art. 34(3)(a) Encryption Test<br/>+ Availability Loss Check"]
    ENISA -- "Risk > Low" --> UODO["DPA / PUODO (Art. 33): 72h from T0_GDPR<br/>+ Internal Breach Register Art. 33(5)"]
    ENISA -- "High Risk" --> SUBJ["Data Subjects (Art. 34)<br/>Draft Notice + PESEL mObywatel Guide"]

    INC --> AI{"High-Risk AI System<br/>(EU AI Act Annex III)?"}
    AI -- "Yes (Art. 73)" --> AIA["EU AI Act / National AI Authority<br/>2d (CI) · 10d (Fatality) · 15d"]
    AI -- "No (Shadow AI)" --> GDPR
```

### ENISA (2013) Breach Severity Methodology

The module implements the official European Union Agency for Cybersecurity (ENISA) quantitative scoring model on a **0.25 – 6.00** scale, extended with GDPR Art. 34(3)(a) strong-encryption mitigation logic (explicitly disallowing risk exemption when encryption or ransomware results in permanent loss of availability without verified backups):

$$SE = (DPC \times EI) + CB$$

- **$DPC$** (*Data Processing Context*) — processing context and sensitivity of compromised data categories (basic, financial, behavioral, GDPR Art. 9 special categories).
- **$EI$** (*Ease of Identification*) — how readily a natural person can be uniquely identified from the exposed attributes.
- **$CB$** (*Circumstances of Breach*) — loss of confidentiality, integrity, or availability, plus malicious intent indicators (*double extortion* / ransomware).

### Generated Reporting Artifacts (6 Zero-PII Drafts)

| Draft Document | Legal Basis / Regime | Default SLA | Scope & Specifics |
| :--- | :--- | :--- | :--- |
| **CSIRT Early Warning** | NIS2 / KSC (S46) | **24 hours** from $T_0$ | Initial assessment of unlawful/malicious action and cross-border impact |
| **CSIRT Incident Notification** | NIS2 / KSC (CSIRT NASK/GOV/MON) | **72 hours** from $T_0$ | Updated severity assessment, initial indicators of compromise (IoCs) |
| **DORA / KNF Notification** | DORA Art. 19 / RTS 2025/301 | **4h → +72h → +1 mo.** | Applies *lex specialis* rule to prevent duplicate NIS2 filing |
| **Supervisory Authority Notice** | GDPR Art. 33 (PUODO / Lead DPA) | **72 hours** from $T_{0,\text{GDPR}}$ | ENISA score breakdown, data categories, mitigation steps, Art. 33(5) register baseline |
| **Data Subject Communication** | GDPR Art. 34 | **Without undue delay** | Plain-language notice; PL template includes **mObywatel** PESEL freeze & **BIK** alert guidance |
| **Final Report (RCA)** | NIS2 / KSC / DORA | **+1 month** | Root Cause Analysis (RCA), remediation controls, and lessons learned |

---

## 5. Zero-PII Cryptographic Audit Ledger

Every anonymization pass, consolidated HIL adjustment, and triage calculation is appended to a serialized queue (`auditQueue`), forming a **tamper-evident evidentiary chain** completely free of personal data:

```mermaid
flowchart LR
    G["GENESIS BLOCK<br/>256-bit CSPRNG<br/>(Per-Session Seed)"] --> E1["ENTRY #1 (Module 1)<br/>prevHash = H(Genesis)<br/>SHA-256 / HMAC-SHA256"]
    E1 --> E2["ENTRY #2 (HIL Override)<br/>prevHash = H(Entry #1)<br/>SHA-256 / HMAC-SHA256"]
    E2 --> E3["ENTRY #3 (ENISA Triage)<br/>prevHash = H(Entry #2)<br/>SHA-256 / HMAC-SHA256"]
    E3 -. "verifyAuditChain()" .-> OK["Integrity Verification<br/>Altering 1 byte breaks the chain"]
```

Sample record structure after canonical JSON serialization (`canonicalStringify`):

```json
{
  "schema": "safe-ai-audit-ledger/v1.0",
  "seq": 3,
  "timestampUtc": "2026-12-13T21:40:12.000Z",
  "module": "MODULE_1_ANONYMIZE",
  "piiStored": false,
  "docSha256Prefix": "a94f81c0e2b7d310",
  "classification": "STRICTLY_CONFIDENTIAL",
  "countsByCategory": { "PERSON": 2, "PESEL": 1, "HEALTH_ART9": 1, "IBAN": 1 },
  "hmacKeyFingerprint": "7c2e9a41b0",
  "prevHash": "9f3c4e18b7a2...6d01",
  "entryHash": "4b8e21a0c9f5...e73a"
}
```

- **Hybrid Offline Cryptography (RFC 6234):** Uses native `WebCrypto SubtleCrypto` with a full pure-JavaScript fallback for SHA-256 and HMAC-SHA256 — ensuring identical cryptographic signing and verification even in unprivileged `file://` contexts where browsers restrict parts of `SubtleCrypto`.
- **Native Multi-Page PDF 1.4 Generator:** Builds A4 audit reports locally with full Polish diacritics support (Windows-1250 encoding) and zero external libraries (`buildZeroPiiPdfBytes`), structurally isolating and excluding the Token Vault, Diff preview, Re-ID tab, and raw HMAC key.
- **Hardened CSV Export:** Generates UTF-8 BOM spreadsheets with active **CSV Formula Injection (DDE)** neutralization (prefixing cells starting with `=`, `+`, `-`, `@`, `\t`, or `\r` with a leading apostrophe).
- **Controlled Session Wipe (`purgeAllVolatileRam()`):** Two-stage zeroing of in-memory structures followed by regenerating a fresh 256-bit CSPRNG genesis seed for subsequent operations.

---

## 6. Threat Model and Audit Verification

Summary of key threat vectors mitigated directly inside the application architecture alongside independent verification steps for security auditors and Data Protection Officers (DPOs). For complete trust boundaries and vulnerability reporting procedures, see [`SECURITY.md`](./SECURITY.md).

| Threat Vector | Implemented Defense Mechanism | Independent Verification Method |
| :--- | :--- | :--- |
| **Document exfiltration / hidden telemetry** | `CSP: default-src 'none'; connect-src 'none'; form-action 'none'` + zero external fonts, analytics, or scripts | Open `DevTools → Network` while processing a file; outbound request count must remain **0** |
| **Residual traces on shared workstations** | Volatile RAM only; zero calls to `localStorage`, `sessionStorage`, `IndexedDB`, or `cookie` + `purgeAllVolatileRam()` | Inspect `DevTools → Application → Storage`; all browser storage containers remain empty |
| **Accidental PII exposure when printing (Ctrl+P)** | `@media print` rules unconditionally suppress the Token Vault, Re-ID tab, Diff view, and HMAC key field | Open browser Print Preview immediately after anonymizing a document |
| **PII leakage into audit metadata fields** | Built-in PII Guard scans and sanitizes *“Case ID”* and *“Operator”* fields (names, emails, PESEL, IBAN, phone, IP) prior to logging | Enter a synthetic PESEL or email in the *Operator* field and verify sanitizer interception |
| **Malicious document DoS (PDF/ZIP bomb, ReDoS)** | Hard object, page, and decompression buffer caps + `isSafeUserRegex` static guard with 80 ms/rule timeout | Execute the built-in self-diagnostic suite (`runEngineSelfTest`) |
| **Post-hoc audit log tampering** | Canonical `prevHash` hash chain (SHA-256 / HMAC-SHA256) validated against RFC 6234 test vectors | Modify a single character in an exported JSON ledger and run chain verification |

---

## 7. Safe AI vs. Market Alternatives

| Evaluation Criterion | **Safe AI** | Enterprise DLP (e.g., Microsoft Purview) | Paid LLM Tiers (Business / Team / Ent.) | Free SaaS Anonymizers |
| :--- | :---: | :---: | :---: | :---: |
| **Licensing & Infrastructure** | **Proprietary (*All Rights Reserved*)** — zero server/cloud cost; licensed on request | $42–60/user/mo. + MDM | $20–60+/user/mo. | Free (paid with data privacy) |
| **Processing Location** | **100% local (RAM + CSP)** | Vendor cloud / endpoint agents | Vendor servers (requires DPA) | Uploads raw PII to third-party servers |
| **Polish Specificity (PESEL, PL Declensions)** | **Full (13 validators + PL inflections)** | Requires manual SIT rules | No local anonymization | Typically EN/US-only |
| **Local LLM Re-Identification (Re-ID)** | **Yes (RAM only)** | None | N/A (model receives raw data) | Rare (mapping stored server-side) |
| **GDPR / DORA / NIS2 / AI Act Triage** | **Yes (ENISA + 6 drafts)** | None (requires separate GRC/SOAR) | None | None |
| **Zero-PII Cryptographic Audit** | **Yes (SHA-256 / HMAC + PDF)** | Cloud audit logs | Basic logs (Enterprise only) | None |
| **Air-Gap & BYOD without IT Dept.** | **Instant (`file://` in licensed build)** | Requires Intune/Jamf | Requires account provisioning | Requires constant internet access |

---

## 8. Online Demo and Air-Gap Deployment

### Online Interactive Demo (Google Sites)
- **Project Overview Page:** https://sites.google.com/student.pwr.edu.pl/safeai
- **Launch Demo Application:** https://sites.google.com/student.pwr.edu.pl/safeai/safe-ai

The online demonstration includes **20 built-in training scenarios** (10 for Module 1 + 10 for Module 2 covering healthcare, schools, municipalities, financial institutions, law firms, and DevOps teams), an interactive guided walkthrough (*Tour*), and the full engine self-diagnostic suite (`runEngineSelfTest`).

> [!TIP]
> When evaluating the online demo, use the built-in training scenarios or synthetic test data. For production workflows involving real sensitive documents, the recommended deployment model is the licensed, isolated Air-Gap artifact executed locally from disk (`file://`).

### Full Air-Gap Deployment (Licensed Use Only)
Authorized organizations receive a standalone `SafeAI.html` artifact accompanied by its official SHA-256 digest for independent integrity verification prior to execution on offline workstations:

```bash
# Verify integrity of the delivered artifact (Linux / macOS)
shasum -a 256 SafeAI.html

# Verify integrity of the delivered artifact (Windows PowerShell)
Get-FileHash .\SafeAI.html -Algorithm SHA256
```

---

## 9. Public Repository Structure

The core application source code (single-file `SafeAI.html` build, binary parsers, anonymization engine, and triage logic) is maintained in a separate private repository. This public repository contains the technical documentation, the informational project landing page, security policy, licensing terms, and visual assets:

```text
SafeAI/
├── landing/
│   └── index.html              # Informational project landing page (embedded on Google Sites)
├── docs/
│   └── assets/
│       ├── header-dark.svg     # Header graphic for GitHub dark theme
│       └── header-light.svg    # Header graphic for GitHub light theme
├── LICENSE                     # Licensing terms (Proprietary — All Rights Reserved)
├── SECURITY.md                 # Security architecture, trust boundaries, and CVD policy
└── README.md                   # Primary technical documentation and specification
```
---

## 10. License and Copyright

Copyright © 2026 **Jakub Hordyński**. All Rights Reserved.

The **Safe AI** project in its entirety — including source code, compiled HTML artifacts (including the online demonstration hosted on Google Sites), custom parsers, anonymization rules, incident triage logic, cryptographic implementations, documentation, diagrams, and visual assets — is the exclusive proprietary intellectual property of the author (*proprietary software*).

- Public availability of this repository and the online demonstration **grants no license of any kind** (neither commercial, non-commercial, nor open source).
- Copying, reproducing, deobfuscating, reverse-engineering, modifying, redistributing, deploying in organizational environments, or using any portion of this project to train or evaluate AI/ML models without prior explicit written authorization from the author is strictly prohibited.
- Full legal terms are set out in [`LICENSE`](./LICENSE).

---

> [!NOTE]
> **Legal Disclaimer:** Safe AI is a technical tool designed to assist with data loss prevention and preliminary cybersecurity incident triage. Generated classifications, risk assessments, ENISA scores, and draft notifications do not constitute binding legal advice. Final legal qualification and official regulatory submissions (PUODO/DPA, CSIRT, KNF/NCA, National AI Authority) must be reviewed and approved by the Data Controller, Data Protection Officer (DPO), or qualified legal counsel.

**Author:** Jakub Hordyński
