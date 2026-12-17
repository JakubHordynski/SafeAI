# Security Policy — Safe AI (`SECURITY.md`)

This document defines the security architecture of **Safe AI**, its trust boundaries, supported distribution channels, Coordinated Vulnerability Disclosure (CVD) process, and independent audit verification procedures.

> [!IMPORTANT]
> **Do not report security vulnerabilities in public GitHub Issues or Pull Requests.** All suspected vulnerabilities must be reported strictly through the confidential channels listed in [Section 5. Reporting a Vulnerability](#5-reporting-a-vulnerability).

---

## 1. Security Architecture and Trust Boundary

**Safe AI** is built on a **Zero-Backend / Client-Side Air-Gap** model. All operations — binary document parsing, PII detection and redaction, regulatory risk calculation, cryptographic hashing/signing, and report export — execute exclusively within the volatile memory (RAM) of the user's browser.

### Hard Isolation Boundaries
1. **Network Isolation (CSP):** The application declares and enforces `Content-Security-Policy: default-src 'none'; connect-src 'none'; object-src 'none'; form-action 'none'` at the browser engine level. This blocks outbound network requests (`fetch`, `XMLHttpRequest`, `WebSocket`, `EventSource`, `sendBeacon`), external scripts, web fonts, media loading, and form submissions.
2. **Zero Persistence:** The application never reads from or writes to `localStorage`, `sessionStorage`, `IndexedDB`, `Cache API`, `WebSQL`, or `cookies`. Closing the browser tab or invoking `purgeAllVolatileRam()` destroys session state within the application execution context.
3. **Zero Supply-Chain Dependencies:** No external npm packages or CDN scripts are loaded at runtime, eliminating third-party script injection risks and passive metadata leakage via static asset requests.

### Online Demo vs. Licensed Air-Gap Artifact

| Security Dimension | Online Demo (Google Sites) | Licensed Air-Gap Artifact (`SafeAI.html`) |
| :--- | :--- | :--- |
| **Execution Environment** | Isolated `<iframe>` hosted on Google Sites infrastructure (`*.googleusercontent.com`) | Local standalone file opened directly from disk (`file://`), including on physically offline hosts |
| **Code Form** | Minified and obfuscated (intellectual property protection) | Delivered with an official SHA-256 checksum; full source code review available under NDA |
| **Recommended Use** | Presentations, functional evaluation, 20 built-in training scenarios, synthetic data | Processing real sensitive organizational documents in isolated environments |

---

## 2. Security Guarantees vs. Residual Risks (Out of Trust Boundary)

A transparent threat model distinguishes between controls enforced by **Safe AI** and layers governed solely by the host operating system and endpoint hygiene.

| Area | Guaranteed by Safe AI (In Trust Boundary) | Outside Trust Boundary (Host OS / User Responsibility) |
| :--- | :--- | :--- |
| **Network Traffic** | Zero outbound network requests initiated by application code (`connect-src 'none'`) | Telemetry from the browser vendor, OS background services, VPN clients, or third-party browser extensions |
| **Memory & Disk** | Zero browser storage API usage; explicit in-app RAM zeroing (`purgeAllVolatileRam()`) | JS engine garbage collection timing, OS paging/swap files (`pagefile.sys` / `swap`), hibernation images, kernel crash dumps |
| **Input & Clipboard** | Deterministic text redaction, supported format extraction, `@media print` suppression | OS clipboard history managers (e.g., Windows Clipboard History), keyloggers, malicious browser extensions, screen-capture tools |
| **OCR & Scanned Images** | Diagnostics and explicit operator warnings for image-only PDFs lacking a text layer | Sensitive data burned into pixels inside scanned images/photos (no built-in OCR; scanned files require manual review) |
| **External LLM Workflow** | Local prompt anonymization and in-memory token restoration (Re-ID) | Manually pasting unredacted files into an external LLM or disclosing contextual *quasi-identifiers* sufficient for indirect re-identification |

---

## 3. Defense-in-Depth Mechanisms

### 3.1. Binary Parser Hardening and Resource Caps
All input files are inspected via binary signatures (*magic bytes*) rather than trusting file extensions, and are constrained by strict client-side anti-DoS ceilings:
- **Global Intake Limit:** Max **15 MB** file size and **250,000 characters** of extracted text.
- **Anti-PDF-Bomb Controls:** Max **25,000 PDF objects**, **500 pages**, and **32 MB** decompression buffer across `FlateDecode` / `LZW` streams; explicit detection and safe rejection of encrypted PDFs (`/Encrypt`).
- **Anti-ZIP-Bomb Controls (DOCX/XLSX/PPTX/ODT/EPUB/ZIP):** Max **2,000 archive entries**, **20 MB** per uncompressed entry, and **30 MB** total uncompressed payload.
- **Active Content Stripping (HTML/XHTML):** Removal of `<script>`, `<style>`, and `<svg>` nodes during text extraction.

### 3.2. Anti-ReDoS Protection for Custom Rules
User-defined organizational rules (capped at 50 custom rules and 80 whitelist entries) are guarded by a two-layer defense against Regular Expression Denial of Service:
1. **Static Validation (`isSafeUserRegex`):** Rejects patterns containing nested quantifiers or ambiguous alternations prone to catastrophic backtracking.
2. **Runtime Execution Fuse:** Enforces a strict **80 ms timeout per rule**.

### 3.3. Zero-PII Output Controls
- **Audit Metadata PII Guard:** Metadata inputs (*“Case ID”*, *“Operator”*) are scanned and scrubbed of PESEL numbers, IBANs, emails, phone numbers, IP addresses, and personal names before writing to `auditQueue`.
- **Print Protection (`@media print`):** Print stylesheets unconditionally hide the Token Vault, Re-ID tab, Diff comparison pane, and HMAC key field.
- **Native PDF 1.4 Export Isolation (`buildZeroPiiPdfBytes`):** The built-in PDF generator is structurally decoupled from the Token Vault, source document buffers, and raw HMAC secrets.
- **CSV Formula Injection (DDE) Neutralization:** Exported CSV cells beginning with `=`, `+`, `-`, `@`, `\t`, or `\r` are safely prefixed with an apostrophe.

### 3.4. Cryptographic Audit Integrity
- Every ledger entry is serialized via canonical JSON (`canonicalStringify`) and cryptographically chained via `prevHash` back to a per-session 256-bit CSPRNG genesis block.
- Hybrid **RFC 6234** cryptographic engine (`WebCrypto SubtleCrypto` + pure-JS SHA-256 / HMAC-SHA256 fallback), validated via `verifyAuditChain()` and `runEngineSelfTest`.

---

## 4. Supported Versions and Distribution Channels

Security updates and Coordinated Vulnerability Disclosure (CVD) apply exclusively to official distributions originating from the author:

| Channel / Distribution | Security Support Status | Notes |
| :--- | :---: | :--- |
| **Official Online Demo** (`sites.google.com/student.pwr.edu.pl/safeai`) | :white_check_mark: Supported | Current showcase build |
| **Licensed Air-Gap Artifact** (delivered directly by the author with SHA-256 digest) | :white_check_mark: Supported | Updates provided through the licensing channel |
| **Unauthorized copies, forks, mirrors, or modified builds** | :x: Unsupported | Unverified integrity and in violation of [`LICENSE`](./LICENSE) |

---

## 5. Reporting a Vulnerability

If you discover a potential security vulnerability in Safe AI (either in the online demo or in a licensed Air-Gap build), please report it responsibly and confidentially.

### Preferred Reporting Channels
1. **GitHub Private Vulnerability Reporting:** Navigate to **Security → Advisories → Report a vulnerability** in this repository *(preferred — provides a private encrypted GitHub workflow)*.

### What to Include in Your Report
To help reproduce and resolve the issue efficiently, please include:
- A clear summary of the vulnerability and the affected component (e.g., PDF parser, CSP enforcement, `isSafeUserRegex`, CSV/PDF exporter, audit ledger).
- Step-by-step reproduction instructions (*Proof of Concept*) along with expected vs. actual behavior.
- Browser name, version, and operating system.
- Estimated security impact (e.g., CSP bypass, PII leakage into a Zero-PII report, anti-ZIP-bomb limit bypass).

> [!WARNING]
> **Do not submit real sensitive data:** Use exclusively synthetic or fictitious data in reports and PoC files. **Never attach real client, patient, or employee records, nor live API keys or credentials.**

### Target Response SLAs

| Handling Stage | Target Turnaround |
| :--- | :--- |
| **Acknowledgement of Receipt** | Within **48 business hours** |
| **Initial Triage & Reproduction Confirmation** | Within **5 business days** |
| **Remediation Status Updates** | Every **7 days** (for Critical and High severity findings) |
| **Fix Target (Critical / High — CVSS ≥ 7.0)** | Prioritized — target **7–14 days** |
| **Fix Target (Medium / Low — CVSS < 7.0)** | Next scheduled release (**30–60 days**) |

---

## 6. Scope and Rules of Engagement

### In Scope
- Bypassing `Content-Security-Policy` or triggering unauthorized outbound network requests from within the application.
- **Cross-Site Scripting (XSS)**, HTML injection, or arbitrary script execution triggered via a crafted input document (`PDF`, `DOCX`, `XLSX`, `HTML`, `EML`, `RTF`, `SVG`, `CSV`).
- Bypassing resource protection limits (anti-PDF-bomb, anti-ZIP-bomb, 80 ms / `isSafeUserRegex`) resulting in browser tab hang/crash on inputs within documented size limits.
- Leakage of PII or HMAC keys into the Zero-PII audit ledger, JSON/CSV/PDF exports, print output (`@media print`), or persistent browser storage (`Storage` / `Cookies`).
- Bypassing **CSV Formula Injection** neutralization.
- Flaws in the cryptographic audit chain (`canonicalStringify`, `SHA-256`, `HMAC-SHA256`, `verifyAuditChain()`) enabling undetected tampering with historical entries.
- Critical logic defects in mathematical validators or the $O(N)$ overlap engine causing systematic omission of valid, unambiguous standard identifiers (e.g., valid PESEL or IBAN values in standard formatting).

### Out of Scope
- Vulnerabilities in **Google Sites**, **Google Workspace**, or Google infrastructure itself (report directly to the *Google Vulnerability Reward Program*).
- Volumetric DoS/DDoS attacks or automated high-rate scanning directed at Google Sites URLs.
- Endpoint malware, malicious browser extensions, keyloggers, or vulnerabilities in the underlying browser engine.
- Lack of OCR for image-only scans and photos without a text layer (a documented architectural boundary).
- Social engineering, phishing, or physical attacks.
- Automated scanner reports lacking a verified, reproducible *Proof of Concept*.

### Good-Faith Security Research & License Boundary (*Safe Harbor*)
- Security research conducted in good faith, strictly within the scope above, and adhering to coordinated disclosure (no public disclosure prior to remediation and mutually agreed release timing) is welcomed.
- **Proprietary Rights Reservation:** This Security Policy **does not waive or modify [`LICENSE`](./LICENSE)** and grants no license to copy, clone, modify, host, redistribute, or commercially exploit Safe AI. Decompiling or deobfuscating the online demonstration build for any purpose beyond reporting a specific security vulnerability — in particular to extract source code, parsers, or proprietary rules — remains strictly prohibited.

---

## 7. Independent Verification Procedure for Auditors and DPOs

A Data Protection Officer (DPO) or security auditor can independently verify Safe AI's core security guarantees in six steps:

1. **Network Isolation Test (Zero-Exfiltration):** Open `DevTools → Network` (enable *Preserve log*), load a test document or built-in scenario, and run Anonymization, Incident Triage, and PDF/CSV/JSON exports. Confirm the application generates **0 outbound network requests**.
2. **Persistence Test (Zero-Storage):** Open `DevTools → Application → Storage` and verify that `Local Storage`, `Session Storage`, `IndexedDB`, `Cache Storage`, and `Cookies` remain empty before, during, and after processing.
3. **Print Protection Test:** After anonymizing a document, invoke Print Preview (`Ctrl+P` / `Cmd+P`) and confirm that the Token Vault, Diff view, Re-ID tab, and HMAC key input are completely excluded from rendered print pages.
4. **Audit Metadata PII Guard Test:** Enter a synthetic PESEL or email address into the *Operator* / *Case ID* field, trigger an audit entry, and verify that the sensitive string is sanitized prior to storage and absent from JSON/CSV/PDF exports.
5. **Audit Chain Integrity Test:** Export the audit ledger as JSON, alter a single character in any entry, and run chain verification — the verifier must detect and flag the broken hash chain.
6. **Self-Diagnostic & Checksum Verification (Air-Gap Build):** Run `runEngineSelfTest` to verify RFC 6234 cryptographic test vectors and parser guards, and compare the locally computed `SHA-256` hash of `SafeAI.html` against the official digest provided by the author.

---

**Security Maintainer:** Jakub Hordyński  
**Last Updated:** December 2026
