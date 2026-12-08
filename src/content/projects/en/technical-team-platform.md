---
title: Technical & Logistics Team Platform
summary: An internal web app for tasks, requests for quotation, infrastructure inspections, registers and contracts, moved to Docker and developed in frequent, documented releases.
kind: company
year: 2026
role: Development, deployments and maintenance
stack: [PHP, JavaScript, MariaDB, Rukovoditel, Docker, nginx, PowerShell, GPG]
metric: { value: "19", label: "releases in seven weeks (2.0–2.9.5)" }
order: 7
---

## Context

The technical and logistics teams of an electronics manufacturer work in one application built on the open-source Rukovoditel system. They use it for tasks, requests for quotation (RFQ), department quotes and registers. The installation used to run on Windows with XAMPP, without repeatable deployments or backups.

## Solution

I moved production to Docker containers with separate DEV, TEST and LIVE instances. A wizard deploys a chosen version: it takes a backup, updates the containers and applies migrations. Backups run without stopping the app and are encrypted with a GPG public key. The database change log is archived every 15 minutes.

I extended the application's modules:

- **RFQ** — WIN and LOSE status rules, recording a win only after SMTP confirms the notifications were sent, personal report filters, and production folders per project version with availability indicators for BOMs, Gerbers and documentation,
- **technical team tasks** — estimated work time, confirming hours on completion and copying the time total into SAP,
- **infrastructure list** — an inspection plan, e-mail reminders, a timeliness report and PL/EN views,
- **chemical-substances register** — withdrawing entries with a reason while keeping their history,
- **customer contracts** — contract and folder statuses, with a refresh of all of them at once.

Every release has a user-facing description on a “What's new” page, and the footer shows the version and commit, which makes bug reports easier.

## Outcome

Between 23 October and 8 December 2026 the platform received 19 releases, from 2.0 to 2.9.5. Each followed the same path: backup, container update, migrations and a check of the result.

## My role

- moving production to Docker, backups and restore,
- developing the RFQ, tasks, infrastructure, register and contracts modules,
- releases, a user-facing changelog and documentation,
- working with AI agents (Codex, Claude Code) on branches and pull requests.
