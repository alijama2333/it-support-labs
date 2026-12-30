# Cyber Field Notes: Ali Jama

Hands-on IT support and security labs, written up the way I would document real work. I'm targeting **1st-line IT support / service desk** roles, with a longer-term goal of identity and access management (IAM) and cloud security.

MSc Computer Science (University of Liverpool, in progress) · BSc Biomedical Science (LJMU)

## Projects

| Project | What it shows |
|---|---|
| [Active Directory Home Lab](ad-home-lab/) | Built a Windows Server 2022 domain (LAB.local) in VirtualBox and joined a Windows 11 client. Covers password resets, account unlocks, disabling, re-enabling and expiring accounts, security groups, share and NTFS permissions, and mapped drives. |
| [Microsoft 365 Administration Lab](m365-lab/) | Microsoft 365 Business Premium trial tenant: users, licences, least-privilege admin roles, password and MFA resets, compromised-account response, shared mailboxes, a full leaver process and a Conditional Access policy requiring MFA. |
| [IT Service Desk Ticketing Project](ticketing/) | Set up a service desk in Jira Service Management and took a password-reset ticket through its full lifecycle: logged, worked, fixed in my AD lab, confirmed by the user and closed. |
| [AD User Lifecycle Notes](ad-user-lifecycle.md) | Reference notes on OUs, groups and joiner/mover/leaver processes. |
| [INC-001: SSH Brute-Force and Root Compromise](mission-reports/INC-001/incident-report.md) | Linux auth.log investigation, timeline and containment plan. |
| [INC-002: Data Exfiltration via Compromised CI/CD Credentials](mission-reports/INC-002/incident-report.md) | Incident investigation and formal report. |
| [Log Triage Script](tools/) | Python script that counts failed logins in auth logs. |
| [Logbook](logbook.md) | Running log of what I've worked on. |

## Coming next

- Hybrid identity lab: on-prem AD synced to Entra ID with Cloud Sync

## Skills

Active Directory · Microsoft 365 / Entra ID · Windows Server 2022 · Windows 11 · Jira Service Management · DNS / DHCP / IP addressing · File share and NTFS permissions · Incident reporting · Linux log analysis · Python basics
