# VCF Trusted Certificate Import UI — Technical Wiki

## Scope

This wiki documents the current **VCF Trusted Certificate Import UI** implementation:

```text
VCFTrustedChainTool-ShellStreamUI-v3.0.2.ps1
```

The current version is a **standalone Windows PowerShell WinForms tool** that imports trusted proxy/root CA certificates into VMware Cloud Foundation appliance trust stores using **Posh-SSH ShellStream** and an interactive `su -` workflow.

This wiki replaces older documentation that described a WPF/API-driven tool for vCenter, NSX, VCF SDK, and Installer API paths. Those older paths are no longer part of the current ShellStream UI version.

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
11. [Import Workflow Details](#import-workflow-details)
12. [Restart Workflow](#restart-workflow)
13. [Validation Workflow](#validation-workflow)
14. [Logging & Observability](#logging--observability)
15. [Run Folder Layout](#run-folder-layout)
16. [Error Handling](#error-handling)
17. [Configuration & Defaults](#configuration--defaults)
18. [Security Posture](#security-posture)
19. [Performance & UX Considerations](#performance--ux-considerations)
20. [Troubleshooting](#troubleshooting)
21. [FAQ](#faq)
22. [Versioning & Maintenance](#versioning--maintenance)
23. [Change Log](#change-log)

---

## Overview

`VCFTrustedChainTool-ShellStreamUI-v3.0.2.ps1` is a Windows PowerShell / WinForms UI tool for importing trusted CA certificates into VCF appliance trust stores.

The current workflow mirrors the tested manual KB-style process:

```bash
ssh vcf@<target>
su -
KEY=$(cat /etc/vmware/vcf/commonsvcs/trusted_certificates.key)
keytool -importcert ... commonsvcs trusted_certificates.store
keytool -importcert ... Java cacerts
keytool -list -v ... commonsvcs trusted_certificates.store
```

The tool focuses on the trust stores used by **SDDC Manager** and **VCF Installer** appliances. It does **not** replace machine certificates.

A typical use case is importing an enterprise SSL inspection proxy CA, partner root CA, or internal CA so VCF components can trust outbound TLS connections.

---

## Audience

- VCF architects and engineers administering VCF 5.x/9-style environments.
- Operations teams applying trusted proxy/root CA updates.
- Engineers who need a repeatable, auditable way to run the VMware KB-style `keytool` workflow.
- Administrators who can SSH to the appliance as `vcf` and elevate to root with `su -`.

---

## Key Features

- **WinForms UI** with dark theme and resizable layout.
- **Posh-SSH ShellStream** support for reliable interactive `su -` elevation.
- **Target grid** for one or more SDDC Manager / VCF Installer appliances.
- **One certificate at a time** import workflow.
- **No skip logic**: existing aliases are deleted and re-imported.
- **No automatic restart during import**.
- **Restart Services** is a separate on-demand action.
- **Validate Keystore** action saves full verbose keytool output.
- **Results.csv** and **RemediationReport.html** are created per run.
- Full shell output is saved for troubleshooting with known secrets redacted.
- Passwords are not saved to target JSON files.

---

## Architecture at a Glance

```mermaid
flowchart LR
    UI[WinForms UI] --> Orchestrator[Action Controller]
    Orchestrator --> TargetGrid[Targets Grid]
    Orchestrator --> CertPrep[Certificate Normalization]
    Orchestrator --> SSH[Posh-SSH Session]
    SSH --> ShellStream[Interactive ShellStream]
    ShellStream --> SU[su - to root]
    SU --> Import[Keytool Import Workflow]
    SU --> Validate[Keytool Validation Workflow]
    SU --> Restart[Restart Services Workflow]
    Import --> Reports[Run Folder Artifacts]
    Validate --> Reports
    Restart --> Reports
    Orchestrator --> Log[UI Log + File Log]
    Orchestrator --> Results[Results.csv / RemediationReport.html]
```

### Design highlights

- The tool does not use API-based trust import paths.
- ShellStream is used because `su -` requires an interactive password prompt.
- Import, validate, and restart are separate actions.
- Validation writes a full `keytool -list -v` report that can be reviewed after each operation.

---

## Prerequisites & Installation

### Workstation prerequisites

- Windows workstation.
- PowerShell.
- `Posh-SSH` PowerShell module.
- Network access to target appliance SSH port, usually `22`.
- Certificate file to import, such as `.cer`, `.crt`, `.pem`, or `.der`.

### Optional modules shown in UI

The UI still displays VMware.PowerCLI prerequisite state for visibility, but the current ShellStream import workflow does **not** require PowerCLI.

### Install Posh-SSH manually

```powershell
Install-Module Posh-SSH -Scope CurrentUser
```

Or use the **Install Posh-SSH** button in the UI.

### Appliance prerequisites

Per target, the tool requires:

- SSH username, usually `vcf`.
- SSH password.
- Root password for interactive `su -`.
- Access to `/etc/vmware/vcf/commonsvcs/trusted_certificates.key` after elevation.
- Access to run `keytool` and the SDDC Manager restart script after elevation.

Direct root SSH is not required.

---

## UI Walkthrough

### Prerequisites

Displays:

- PowerShell version.
- Posh-SSH status.
- VMware.PowerCLI status.

Buttons:

- **Recheck**
- **Install Posh-SSH**
- **Install PowerCLI**

### Certificate / Alias

Fields:

- Local certificate path.
- Alias to import.

Example aliases:

```text
DominionProxy1
VCFSSLPROXY
CorporateRootCA
```

Keytool commonly displays aliases in lowercase in the validation output.

### Targets

Columns:

- **Host (FQDN/IP)**
- **Type**: `SDDC-Manager` or `VCF-Installer`
- **Login Username**
- **Login Password**
- **Root Password for su -**
- **Port**

Toolbar:

- **Add Row**
- **Remove Selected**
- **Load Targets**
- **Save Targets**
- **Generate Example JSON**

Passwords are entered in the grid but are intentionally not saved to JSON.

### Workflow Notes

The UI shows a summary of the current workflow:

```text
Import = upload cert, su -, KEY=cat trusted_certificates.key, force delete alias,
import commonsvcs, import Java cacerts, validate and save keytool report.
Restart is separate.
```

### Per-Target Results

Displays action status for each target:

- Test
- Import
- Validate
- Restart

### Log

Displays real-time structured log output.

**Open Log** opens the current run log file.

### Actions

- **Browse**: select reports path.
- **Test Login**: verify SSH login.
- **Import Cert**: import the selected certificate and validate alias presence. Does not restart services.
- **Validate Keystore**: generate a full keytool report and verify the selected alias.
- **Restart Services**: run the restart script on demand.
- **Close**: exit the UI.

---

## Quick Start

1. Launch the script:

```powershell
.\VCFTrustedChainTool-ShellStreamUI-v3.0.2.ps1
```

2. Confirm **Posh-SSH** is found under **Prerequisites**.
3. Browse to a local certificate file.
4. Enter an alias.
5. Add or load target rows.
6. Enter SSH and root passwords.
7. Click **Test Login**.
8. Click **Import Cert**.
9. Repeat import for additional certificates as needed.
10. Click **Restart Services** once after all imports.
11. Click **Validate Keystore** to generate a fresh full keytool report.

---

## Supported Targets & Behaviors

### SDDC-Manager

Mechanism:

```bash
ssh <user>@<sddc-manager>
su -
keytool ...
```

Notes:

- Default SSH username is typically `vcf`.
- Default port is `22`.
- Import and validation run as root through ShellStream.

### VCF-Installer

Mechanism:

```bash
ssh <user>@<vcf-installer>
su -
keytool ...
```

Notes:

- Uses the same trust-store paths and keytool logic.
- The same UI workflow applies.

### No longer supported in this build

The current v3.x ShellStream UI does not implement:

- vCenter PowerCLI trust import.
- NSX REST trust import.
- VCF SDK trusted-certificate API import.
- Installer API token workflow.
- VCF Operations placeholder workflow.

---

## Certificate Handling

### Accepted formats

- `.cer`
- `.crt`
- `.pem`
- `.der`

### Normalization

If the selected file is already PEM, the file is uploaded as PEM content.

If the selected file is DER-style `.cer`, `.crt`, or `.der`, the tool converts the certificate to PEM and uploads the PEM content.

The uploaded path is:

```bash
/tmp/vcftrust-<alias>.pem
```

### Import unit

The UI is designed to import one certificate at a time. To import multiple certificates, repeat the import workflow with a unique alias for each certificate.

---

## Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as WinForms UI
    participant ORC as Action Controller
    participant SSH as Posh-SSH
    participant SH as ShellStream
    participant Root as Root Shell
    participant LOG as Logger
    participant RPT as Run Folder

    User->>UI: Select cert, alias, targets
    User->>UI: Click Import Cert
    UI->>ORC: Start import action
    ORC->>SSH: New-SSHSession
    SSH->>SH: CreateShellStream
    SH->>Root: su - and root password
    Root-->>SH: root prompt
    ORC->>Root: Upload cert to /tmp
    ORC->>Root: Run keytool import workflow
    Root-->>ORC: Import RC and validation RC
    ORC->>Root: keytool -list -v
    ORC->>RPT: Save KeytoolList file
    ORC->>LOG: Update UI log and file log
    ORC->>UI: Add result row
```

---

## Import Workflow Details

The import workflow performs the following steps after `su -` succeeds.

### Read keystore password

```bash
KEY=$(cat /etc/vmware/vcf/commonsvcs/trusted_certificates.key)
```

### Define stores

```bash
COMMON='/etc/vmware/vcf/commonsvcs/trusted_certificates.store'
JAVA='/etc/alternatives/jre/lib/security/cacerts'
```

### Force delete existing alias

```bash
keytool -delete -alias "$ALIAS" -keystore "$COMMON" -storepass "$KEY" >/dev/null 2>&1 || true
keytool -delete -alias "$ALIAS" -keystore "$JAVA" -storepass changeit >/dev/null 2>&1 || true
```

### Import into commonsvcs

```bash
printf 'yes\n' | keytool -importcert \
  -alias "$ALIAS" \
  -file "$CERT" \
  -keystore "$COMMON" \
  -storepass "$KEY"
```

### Import into Java cacerts

```bash
printf 'yes\n' | keytool -importcert \
  -alias "$ALIAS" \
  -file "$CERT" \
  -keystore "$JAVA" \
  -storepass changeit
```

### Validate alias

```bash
keytool -list \
  -keystore "$COMMON" \
  -storepass "$KEY" \
  -alias "$ALIAS"
```

### Generate full report

```bash
keytool -list -v \
  -keystore "$COMMON" \
  -storepass "$KEY"
```

---

## Restart Workflow

Restart is intentionally separate from import.

This allows importing multiple certificates and restarting services once.

The restart button runs:

```bash
printf 'y\n' | /opt/vmware/vcf/operationsmanager/scripts/cli/sddcmanager_restart_services.sh
```

Restart output is saved in:

```text
RestartServices-<host>.txt
```

---

## Validation Workflow

The **Validate Keystore** button runs:

```bash
KEY=$(cat /etc/vmware/vcf/commonsvcs/trusted_certificates.key)
COMMON='/etc/vmware/vcf/commonsvcs/trusted_certificates.store'

keytool -list \
  -keystore "$COMMON" \
  -storepass "$KEY" \
  -alias "$ALIAS"

keytool -list -v \
  -keystore "$COMMON" \
  -storepass "$KEY"
```

If the alias validation fails, the UI marks the target as failed.

The full verbose report is saved in:

```text
KeytoolList-<host>-<alias>.txt
```

---

## Logging & Observability

### Log file

Each launch creates a structured log:

```text
VCFTrust-YYYYMMDD-HHMMSS.log
```

### Log format

```text
[yyyy-MM-dd HH:mm:ss.fff][LEVEL] Message
```

Levels include:

- `INFO`
- `WARN`
- `ERROR`
- `PASS`
- `FAIL`

### Full shell output

Import actions save full shell output to:

```text
FullShellOutput-Import-<host>-<alias>.txt
```

Known SSH/root passwords are redacted.

### Keytool output

Validation output is saved to:

```text
KeytoolList-<host>-<alias>.txt
```

This is the primary evidence file for confirming the certificate exists in the commonsvcs keystore.

---

## Run Folder Layout

Each launch creates:

```text
VCFTrust-Run-YYYYMMDD-HHMMSS\
├─ VCFTrust-YYYYMMDD-HHMMSS.log
├─ Results.csv
├─ RemediationReport.html
├─ InitialShellOutput-<host>.txt
├─ FullShellOutput-Import-<host>-<alias>.txt
├─ KeytoolList-<host>-<alias>.txt
├─ RestartServices-<host>.txt
└─ NormalizedCertificate-<guid>.pem
```

### Results.csv columns

```text
Host,Type,Step,Status,Message
```

---

## Error Handling

### Status semantics

- **Pass**: action completed and validation succeeded.
- **Warn**: action completed but a non-fatal issue was detected.
- **Fail**: action failed or validation did not confirm the alias.

### Import failure handling

The import workflow fails if:

- SSH login fails.
- `su -` fails.
- certificate upload fails.
- commonsvcs import returns non-zero.
- Java cacerts import returns non-zero.
- alias validation returns non-zero.
- full keytool report cannot be generated.

### No skip behavior

This version does not skip an alias that already exists. It deletes the alias first, then re-imports the selected certificate.

---

## Configuration & Defaults

### Target defaults

- Type: `SDDC-Manager`
- Username: `vcf`
- Port: `22`

### Target JSON

Passwords are intentionally excluded from saved JSON.

Example:

```json
[
  {
    "TargetName": "pod01sddc01.corp.example.com",
    "Type": "SDDC-Manager",
    "Username": "vcf",
    "Port": 22
  },
  {
    "TargetName": "pod01vcf9installer.corp.example.com",
    "Type": "VCF-Installer",
    "Username": "vcf",
    "Port": 22
  }
]
```

---

## Security Posture

- SSH and root passwords are held in memory only for the current UI session.
- Passwords are not saved to JSON.
- Known secrets are redacted from saved shell output.
- The certificate is copied to `/tmp` on the target appliance for import.
- The tool uses interactive `su -`; direct root SSH is not required.
- The tool does not run REST calls with certificate validation disabled.

---

## Performance & UX Considerations

- Import does not restart services, so multiple certs can be imported before one restart.
- Restart can take several minutes and is intentionally a separate button.
- The UI is resizable and uses a dark theme.
- The action bar has been simplified to avoid clipped buttons.
- The tool opens the current log through **Open Log**; the reports folder path is visible in the action bar.

---

## Troubleshooting

### Test Login passes but Import fails at su

Verify the same credentials manually:

```bash
ssh vcf@<target>
su -
```

If manual `su -` fails, the UI import will fail.

### Import succeeds but application behavior does not change

Run **Restart Services** after all desired certificate imports.

### Certificate does not appear in validation report

Open:

```text
KeytoolList-<host>-<alias>.txt
```

Search for:

```text
Alias name: <alias-lowercase>
```

Keytool commonly displays aliases in lowercase.

### Need to import multiple certificates

Repeat **Import Cert** with a unique alias for each certificate. Then click **Restart Services** once.

### Posh-SSH not found

Click **Install Posh-SSH** or run:

```powershell
Install-Module Posh-SSH -Scope CurrentUser
```

---

## FAQ

### Does this replace machine certificates?

No. This tool adds trusted certificates to appliance trust stores.

### Does Import Cert restart services?

No. Restart is separate by design.

### Do I need root SSH enabled?

No. The tool SSHs as `vcf` or another user and then runs interactive `su -`.

### Can I import several certs?

Yes. Import one cert at a time with a unique alias, then restart services once.

### Why does the alias appear lowercase?

Keytool commonly displays aliases in lowercase. For example, `DominionProxy1` may appear as `dominionproxy1`.

### What file proves the cert was imported?

The main evidence file is:

```text
KeytoolList-<host>-<alias>.txt
```

This file contains the full `keytool -list -v` output for the commonsvcs keystore.

---

## Versioning & Maintenance

```text
Script: VCFTrustedChainTool-ShellStreamUI-v3.0.2.ps1
Version: 3.0.2-shellstream-ui
```

Keep Posh-SSH current:

```powershell
Update-Module Posh-SSH
```

---

## Change Log

### v3.0.2

- Removed **Open Reports** action button to reduce action bar crowding.
- Adjusted bottom action bar layout so **Test Login** is not clipped.
- Preserved ShellStream import, validate, and restart workflows.

### v3.0.1

- Improved dark theme.
- Added resizable layout.
- Fixed prerequisite button clipping.
- Reduced black unused borders when maximized.

### v3.0.0

- First full UI version using ShellStream `su -`.
- Removed Auto-Detect Proxy Cert.
- Removed skip logic.
- Import no longer restarts services automatically.
- Added separate Restart Services and Validate Keystore actions.

### v2.9.1

- CLI validation build proving interactive ShellStream `su -` workflow works.
- Confirmed import and full keytool validation report generation.

### Deprecated earlier versions

Earlier WPF/API versions included vCenter, NSX, SDK, and Installer API behavior. Those workflows are deprecated for this ShellStream UI branch.
