Welcome to the VCF Trusted Certificate Import UI — Technical Wiki!
<img width="1913" height="1069" alt="UI View" src="https://github.com/user-attachments/assets/d66d5e57-f8a9-4117-b331-db9314f89c53" />


> **Scope**: This wiki documents the architecture, design choices, features, and
> operational guidance for `VCF9TrustedCert.ps1` — a WPF-based PowerShell tool that
> imports **trusted SSL certificate chains** into VMware Cloud Foundation (VCF)
> components (vCenter, NSX, SDDC Manager, VCF Installer). This is the **No‑Verbose**
> build with **real-time UI log** and **file logging**.

---

## Table of Contents

1. [Overview](#overview)
2. [Audience](#audience)
3. [Key Features](#key-features)
4. [Architecture at a Glance](#architecture-at-a-glance)
5. [Prerequisites & Installation](#prerequisites--installation)
6. [UI Walkthrough](#ui-walkthrough)
7. [Quick Start](#quick-start)
8. [Supported Targets & Behaviors](#supported-targets--behaviors)
9. [Certificate Handling](#certificate-handling)
10. [Execution Flow](#execution-flow)
11. [Logging & Observability](#logging--observability)
12. [Run Folder Layout](#run-folder-layout)
13. [Error Handling & Idempotency](#error-handling--idempotency)
14. [Configuration & Defaults](#configuration--defaults)
15. [Security Posture](#security-posture)
16. [Performance & UX Considerations](#performance--ux-considerations)
17. [Extensibility Guide](#extensibility-guide)
18. [Troubleshooting](#troubleshooting)
19. [FAQ](#faq)
20. [Versioning & Maintenance](#versioning--maintenance)
21. [Change Log](#change-log)

---

## Overview

`VCF9TrustedCert.ps1` is a Windows Presentation Foundation (WPF) UI tool written in
PowerShell 7 that **imports trusted SSL certificate chains** into core **VCF**
components:

- **vCenter** (via VMware **PowerCLI**)
- **NSX** (via **REST API**)
- **SDDC Manager** (via **VCF SDK**)
- **VCF Installer** (via **Installer API**) with authentication token

The tool focuses on **trusted certificate stores** (what the platforms trust), **not**
replacing machine certificates. A typical use case is adding enterprise or partner
**Root/Intermediate CAs** so that outbound calls, federation, or integrations succeed
without TLS warnings.

This build intentionally **disables Verbose** and **does not use transcript**, providing
clean, structured logs and a deterministic UI log pane.

---

## Audience

- VCF architects and engineers deploying/maintaining VCF 5.x/5.1+/9 aligned
  environments.
- vSphere/NSX administrators responsible for TLS hygiene and platform trust.
- Operations teams executing repeatable, auditable trust updates.

---

## Key Features

- **WPF UI** with target grid (Host, Username, Password, Port, Type) and action buttons.
- **Idempotent imports** to vCenter/NSX/SDDC Manager/Installer; safe to re-run.
- **Real-time UI log** (sync on startup, async after warm-up) and **file logging**
  (`SSLInspect-*.log`).
- **Result artifacts**: `Results.csv`, `ChainDebug.txt`, `ExpectedCAs.txt`.
- **Input formats**: `.p7b/.p7c`, `.cer/.crt`, `.pem` (multi‑PEM supported).
- **Prereq checks** and one-click module installs for VMware.PowerCLI and VCF.PowerCLI.
- **No transcript / No verbose spam** (e.g., module _Importing/Exporting cmdlet_ noise).

---

## Architecture at a Glance

flowchart LR
    UI[WPF UI] -- Grid Inputs --> Orchestrator
    subgraph Script
    Orchestrator[Run/Test Controller]
    Logger[Write-Log (UI + File)]
    CertIO[Cert IO & Analysis]
    Targets[Type Normalization & Defaults]
    end

    Orchestrator -- Load chain --> CertIO
    Orchestrator -- For each target --> Adapter

    subgraph Adapters
    vCenter[PowerCLI Adapter]
    NSX[REST Adapter]
    SDDC[VCF SDK Adapter]
    Installer[Installer API Adapter]
    end

    Adapter --> Logger
    CertIO --> Logger
    Orchestrator --> Logger

    Logger --> File[(SSLInspect-*.log)]
    Logger --> UILog[[Right Pane: Log]]

    Orchestrator --> CSV[Results.csv]
    CertIO --> ChainDebug[ChainDebug.txt]
    CertIO --> ExpectedCAs[ExpectedCAs.txt]
```

**Design highlights**
- *Single orchestrator* governs **Test** and **Run**.
- *Adapters* encapsulate per‑platform logic (PowerCLI, REST, SDK, Installer API).
- *Logger* writes to **UI** and **file** deterministically (no transcript).

---

## Prerequisites & Installation

- **PowerShell 7+** (`pwsh.exe`)
- **WPF/.NET** available on Windows host
- **Connectivity** to component APIs (default **HTTPS 443**)
- **Credentials** with appropriate roles:
  - vCenter: `administrator@vsphere.local` (defaulted)
  - NSX: `admin`
  - SDDC Manager: administrative API user
  - VCF Installer: `admin@local` (token auth)
- **Modules** (auto-install buttons available in UI):
  - `VMware.PowerCLI`
  - `VCF.PowerCLI` (includes VCF SDK modules)

> The script self‑signs on first run and relaunches in **STA** for WPF.

---

## UI Walkthrough

**Top: Prerequisites**
- Shows PowerShell/WPF status, module presence, and optional OpenSSH client.
- Buttons: **Recheck**, **Install VMware.PowerCLI**, **Install VCF.PowerCLI**.

**Certificate Chain**
- Browse to `.p7b/.p7c`, `.cer/.crt`, or `.pem` file containing your CA(s).

**Targets**
- Grid with **Host**, **Username**, **Password**, **Port**, **Type** (`vCenter`, `NSX`,
  `SDDC-Manager`, `VCF-Installer`, `VCF-Operations`).
- Toolbar: **Add Row**, **Remove Selected**, **Load Targets**, **Save Targets**.

**Per‑Host Results**
- Populates during **Test Connection** and **Run**.

**Log** (right pane)
- Real-time log mirroring the `.log` file in the run folder.

**Actions**
- **Open Reports**, **Test Connection**, **Run**, **Close**.

---

## Quick Start

1. Launch:
   ```powershell
   pwsh -ExecutionPolicy Bypass -File .\VCF9TrustedCert.ps1
   ```
2. Verify prerequisites; install modules if needed.
3. Select a **certificate chain** file.
4. Add **targets** (min: Host, Username, Type).
5. **Test Connection** (optional) → validates reachability/auth.
6. **Run** → imports trusted chain to each target.
7. Click **Open Reports** to view artifacts.

---

## Supported Targets & Behaviors

- **vCenter** — Uses **PowerCLI** `Add-VITrustedCertificate` against connected vCenter.
- **NSX** — Calls `POST /api/v1/trust-management/certificates?action=import` with a
  concatenated PEM bundle.
- **SDDC Manager** — Uses **VCF SDK** operation for trusted certificates (`POST
  /v1/sddc-manager/trusted-certificates`).
- **VCF Installer** — Obtains token from `POST /v1/tokens`, then posts the certificate
  to the same trusted-certs endpoint.
- **VCF Operations** — Informational only (no published trust import API).

The tool auto-detects **Installer mode** on SDDC Manager endpoints and routes to the
Installer API when a valid token is returned.

---

## Certificate Handling

**Accepted formats**
- PKCS#7: `.p7b` / `.p7c` (collection imported via `X509Certificate2Collection`)
- Single DER/PEM certificate: `.cer` / `.crt`
- **PEM** with one or more `BEGIN/END CERTIFICATE` blocks (multi‑PEM supported)

**Chain analysis outputs**
- `ChainDebug.txt` — Subject, Issuer, SelfSigned, IsCA (via Basic Constraints and
  KeyUsage), Thumbprint, Validity window.
- `ExpectedCAs.txt` — List of CA thumbprints (uppercase) and normalized subject DNs.

**CA detection logic**
- `BasicConstraints` CA flag → **IsCA**.
- Fallbacks: self-signed subjects or `KeyCertSign` in KeyUsage.

**PEM parsing**
- The script scans for multiple PEM blocks and constructs `X509Certificate2` objects
  per block.

---

## Execution Flow

```mermaid
sequenceDiagram
  autonumber
  actor User
  participant UI as WPF UI
  participant ORC as Orchestrator
  participant CERT as Cert IO
  participant ADP as Target Adapter
  participant LOG as Logger

  User->>UI: Launch script
  UI->>ORC: ContentRendered → New RunDir
  ORC->>LOG: "UI started", "Run folder: ..."
  User->>UI: Browse chain & add targets
  User->>UI: Test Connection / Run
  UI->>ORC: Execute action
  ORC->>CERT: Load & inspect chain
  CERT-->>ORC: Cert objects + CA set
  loop For each target
    ORC->>ADP: Apply per-target import
    ADP-->>ORC: Result (Pass/Info/Fail, message)
    ORC->>LOG: Per-step lines
  end
  ORC->>LOG: Write Results.csv, ChainDebug.txt, ExpectedCAs.txt
```

---

## Logging & Observability

**Why no transcript?**
- PowerShell transcripts hold an **exclusive file lock** and capture module import
  noise. Removing transcript eliminates file lock conflicts and keeps logs clean.

**Write-Log behavior**
- Format: `[$(yyyy-MM-dd HH:mm:ss.fff)][LEVEL] Message`
- Levels used: **INFO**, **WARN**, **ERROR** (no DEBUG/VERBOSE).
- **UI log**: First ~50 lines are appended via **sync** Dispatcher (fast first paint),
  then via **async** Dispatcher for responsiveness. A queue + timer flush handles early
  messages before the UI is fully realized.
- **File log**: UTF‑8 `SSLInspect-*.log` in the run folder.

**Per-host results**
- Grid rows mirror the summary that also goes into **Results.csv**.

**Sample log lines**
```
[2025-11-02 19:41:55.437][INFO] ==== SSLInspect UI started ====
[2025-11-02 19:41:55.444][INFO] Run folder: C:\Staging\SSLInspect-Run-20251102-194155
[2025-11-02 19:42:10.102][INFO] [vcsa80.corp.example.com] vCenter trust updated.
[2025-11-02 19:42:11.511][INFO] [10.10.50.253] Installer API: certificate already present (409).
```

---

## Run Folder Layout

```
SSLInspect-Run-YYYYMMDD-HHMMSS\
  ├─ SSLInspect-YYYYMMDD-HHMMSS.log
  ├─ Results.csv
  ├─ ChainDebug.txt
  └─ ExpectedCAs.txt
```

- **Results.csv** columns: `Host,Type,Step,Status,Message`.
- **ChainDebug.txt**: tabular dump of chain with CA flags and validity.
- **ExpectedCAs.txt**: CA thumbprints and normalized subject DNs.

---

## Error Handling & Idempotency

- **Non-terminating errors** from file writes are suppressed with `-ErrorAction
  SilentlyContinue` to keep UI smooth.
- **vCenter**: PowerCLI errors are caught and surfaced into grid + log.
- **NSX / Installer / SDDC Manager**: HTTP **409** → treated as **idempotent already
  present** and logged as **Info**.
- **Test Connection**: indicates PASS/FAIL + message; does not mutate state.

**Status semantics**
- **Pass** — Operation completed successfully.
- **Info** — No action required (e.g., already present, or advisory notes).
- **Fail** — Operation/validation failed; message includes exception text.

---

## Configuration & Defaults

**Script switches**
- `-NoRelaunch` — Skip STA relaunch (useful for advanced debugging only).
- `-SignedOk`  — Internal flag used after self‑sign to avoid re‑sign loops.
- `-NoAutoSign` — Disable self‑signing (requires policy/environment to allow run).

**Type normalization**
- Accepts flexible inputs (`sddc manager`, `vcf-installer`, `vcf ops`, etc.) and maps
  to canonical types: `vCenter`, `NSX`, `SDDC-Manager`, `VCF-Installer`,
  `VCF-Operations`.

**Type defaults**
- Port **443** for all; Username defaults per type:
  - vCenter → `administrator@vsphere.local`
  - NSX → `admin`
  - SDDC Manager → `administrator@vsphere.local`
  - VCF Installer → `admin@local`
  - VCF Operations → `admin`

**Known username fallbacks**
- If user leaves common defaults/blank, the tool applies type defaults.

---

## Security Posture

- **Credentials** are entered into a WPF **PasswordBox** and kept **in memory only**
  for the run. They are **not logged**.
- **Code signing**: On first run, the script creates a self-signed **Code Signing**
  certificate and signs itself, adding the cert to `CurrentUser\Root` and
  `CurrentUser\TrustedPublisher` for trust in the local context.
- **HTTPS**: REST calls use `-SkipCertificateCheck` solely to bootstrap **trust store
  import**. Once CAs are imported, future interactions can use validated chains.
- **Logging**: Logs avoid including secrets and focus on status, endpoints, and errors.

---

## Performance & UX Considerations

- **No Transcript**: Avoids exclusive file locks and transcript noise.
- **No Verbose**: Prevents PowerShell module import spam.
- **UI Log Warm-up**: First ~50 lines use sync Dispatcher (`Render` priority) to ensure
  immediate visibility; subsequent lines are async for smoothness.
- **Timer + Queue**: Ensures early messages aren’t dropped before the UI is ready.

---

## Extensibility Guide

**Add a new target type**
1. Extend `Get-TypeDefaults` and `Normalize-TargetType` with the canonical name and
   defaults.
2. Implement a new adapter function mirroring `Invoke-NSXCaImport` /
   `Add-SddcTrustedCertificateSDK` style.
3. Update the `switch ($targetType)` in **Run** to call your adapter.
4. (Optional) Extend **Test-Target** with reachability/auth checks.

**Add validation/verify mode**
- Introduce a `Verify` action that retrieves trust stores and compares against
  `ExpectedCAs.txt` (by thumbprint and/or normalized DN set).

**Headless/CLI wrapper**
- Add parameters `-Chain <path> -Targets <json> -Mode Run|Test` and reuse existing
  functions (bypass WPF construction when headless).

---

## Troubleshooting

- **UI Log is blank**
  - Ensure PowerShell **7+** and STA mode (script relaunches itself right away).
  - If nothing prints, run from a console and check for startup errors.

- **PowerCLI/VCF.PowerCLI not found**
  - Use **Install** buttons under Prerequisites; then **Recheck**.

- **vCenter import fails**
  - Verify network ACLs, DNS, and credentials.
  - Check that your chain contains **CA certs**, not just a leaf cert.

- **NSX/Installer returns 409**
  - Expected for idempotent re-imports; it means the CA is already trusted.

- **PEM parse errors**
  - Ensure the file contains one or more valid blocks:
    ```
    -----BEGIN CERTIFICATE-----
    ...
    -----END CERTIFICATE-----
    ```

---

## FAQ

**Does this replace machine certificates?**  
No. It **adds trusted certificates** (CA/intermediate) to trust stores. For vCenter
machine cert rotation, use the dedicated PowerCLI cmdlets.

**Can I import a P7B that contains multiple certs?**  
Yes. The script imports all certs from a PKCS#7 collection and handles them as a chain.

**What’s written to the logs?**  
Structured lines with timestamps and level; no secrets. See the [Logging](#logging--observability)
section for examples.

**Why skip certificate check on REST calls?**  
It’s used **only** to bootstrap the trust import. After trusted CAs are present, you
can enforce full TLS validation for subsequent automation.

---

## Versioning & Maintenance

- Script: `VCF9TrustedCert.ps1`
- Recommended tag: `v1.0 (No-Verbose + UI log stable)`
- Keep modules fresh:
  ```powershell
  Update-Module VMware.PowerCLI
  Update-Module VCF.PowerCLI
  ```

---

## Change Log

- **v1.0** — Initial public/stable build:
  - Removed transcript & all Verbose to eliminate noise and file locks.
  - Fixed UI control bindings and deterministic UI logging.
  - Added idempotent handling for 409 responses on REST/SDK paths.
  - Output artifacts: Results.csv, ChainDebug.txt, ExpectedCAs.txt.

