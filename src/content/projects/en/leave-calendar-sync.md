---
title: Automatic absence calendar from the HR system
summary: A Windows tray app that reads leave requests from the Symfonia R2Płatnik HR system and enters them in an Excel absence calendar on its own, without touching the manager's manual entries.
kind: company
year: 2026
role: Design, implementation and releases
stack: [Python, MS SQL, Excel COM, SQLite, PyInstaller, Windows, pytest]
metric: { value: "600+", label: "automated tests" }
results:
  - { value: "every 1 h", label: "check for new requests on working days" }
  - { value: "600+", label: "automated tests" }
order: 19
---

## Context

A manager at an electronics manufacturer kept the team's absence calendar in Excel. Leave requests went into the Symfonia R2Płatnik HR system and had to be copied into the sheet by hand.

## Problem

The sheet is the manager's working tool: it has comments, colours, formulas and entries the program must not touch. The automation therefore had to be more careful than a person. It could not overwrite anything, lose a request or leave a hung Excel process behind.

## Solution

The program runs in the Windows tray. On working days it reads new and changed requests from a SQL view every hour, using `SELECT` queries only. It writes absence codes into day × employee cells. It handles changes of status and dates, rejections and cancellations, and marks leave that has not started yet.

Before every write it backs up the file and checks that the sheet is not open or out of sync with OneDrive. It writes through a private Excel instance with a watchdog. Every change goes into a journal, so the program's last write can be undone or a whole backup restored. After installation it runs in preview mode for a week, and writing is switched on only after a decision.

The password is kept in Windows Credential Manager. Logs contain no names. Updates come from a company network share: files are replaced in a transaction and rolled back if anything fails. The logic is separated from Excel and the database, so tests run without either.

## Outcome

Release 1.2.0 handles holidays and, for selected accounts, sick leave. Rollout is gradual: a week of preview, then writing after approval. More than 600 tests cover the write rules, undo and updates.

## My role

- analysing the sheet and the data source, the specification and implementation plan,
- implementation with AI agents following the plan, with change reviews,
- the installer, the update mechanism and documentation for the manager and the administrator.
