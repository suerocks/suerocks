# Hi, I'm Sue

Cloud & Identity / Endpoint Engineer based in Toronto, focused on Microsoft Intune, Entra ID, Autopilot, Microsoft 365, and PowerShell automation. This profile showcases sanitized production-inspired scripts, remediations, and runbooks from real-world enterprise endpoint management.

## Core Skills
- **Endpoint & Identity:** Microsoft Intune, Entra ID, Windows Autopilot, Hybrid AD, Conditional Access, Configuration Manager (SCCM)
- **Automation & Tooling:** PowerShell, Microsoft Graph, Win32 App Packaging, Intune Proactive Remediations
- **Certifications:** Microsoft Certified: Azure Administrator Associate (AZ-104), Azure Fundamentals (AZ-900), CompTIA A+ & Network+

## Featured Projects
All endpoint and identity projects live in [endpoint-management-portfolio](https://github.com/suerocks/endpoint-management-portfolio):

1. [Entra & AD Stale Device Cleanup](https://github.com/suerocks/endpoint-management-portfolio/tree/main/entra-stale-device-cleanup) — End-to-end report, approval-gated disable, and delete lifecycle across Entra ID, Intune, Autopilot, and Active Directory with `WhatIf`, Autopilot `[ZTDID]` protection, and undo logging.
2. [Intune Chrome Orphan Remediation](https://github.com/suerocks/endpoint-management-portfolio/tree/main/intune-chrome-remediation) — Detection and remediation scripts fixing broken Chrome installs masked by folder-only Win32 detection rules.
3. [Windows App (Windows 365) Win32 Packaging](https://github.com/suerocks/endpoint-management-portfolio/tree/main/windows-app-win32) — All-user MSIX provisioning script with dependency/licence handling and deployment runbook.
4. [Autopilot Pre-Provisioning M365 Apps Case Study](https://github.com/suerocks/endpoint-management-portfolio/tree/main/autopilot-preprovisioning-m365-apps) — Troubleshooting case study for hybrid join / Reseal restarts interrupting Office installs (Event 1074, C2R error 1115) and resolving via Win32 ODT packaging on the ESP blocking list.
5. [Intune ACE 2007 Remediation](https://github.com/suerocks/endpoint-management-portfolio/tree/main/intune-ace2007-remediation) — Proactive remediation pair detecting and repairing broken 32-bit Access Database Engine 2007 (`Microsoft.ACE.OLEDB.12.0`) OLE DB registrations with IME logging.
6. [Microsoft 365 Apps Update Channel Remediation](https://github.com/suerocks/endpoint-management-portfolio/tree/main/m365-apps-update-channel) — Intune detection and remediation pair enforcing the Monthly Enterprise Channel for Click-to-Run installs.
7. [BYOD Exclude-Group Bulk Add](https://github.com/suerocks/endpoint-management-portfolio/tree/main/byod-exclude-group) — Active Directory lookup and bulk group membership automation from CSV exports.
8. [SCCM User Temp Cleanup](https://github.com/suerocks/endpoint-management-portfolio/tree/main/sccm-temp-cleanup) — Pre-upgrade task sequence script to reclaim disk space across user profiles before Windows 11 upgrades.
