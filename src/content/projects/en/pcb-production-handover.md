---
title: Standardising PCB handover to production
summary: A checklist app for preparing a PCB panel, with data for SAP, plus AI skills that guide the process engineer through the handover in Altium Designer and check the production package before release.
kind: company
year: 2026
role: Design and implementation
stack: [Python, NiceGUI, python-docx, Altium Designer, Gerber, NC Drill, Claude Code, Codex]
metric: { value: "5", label: "panel preparation stages with checklists" }
order: 10
---

## Context

Bringing a new PCB or a new revision into production at an electronics manufacturer takes many steps. The panel and paste stencil, the BOM and Pick&Place files, data for SPI and AOI machines, and ID and Value cards all have to be prepared. Finally, the board data goes into SAP. A missed step only shows up on the production line.

## Solution

A local app, Panel Helper, keeps one active work set. It has five stages with checklists and reminders that depend on the number of board layers. Progress and notes are saved automatically through an atomic file swap. A corrupted save is never overwritten: the app locks editing and keeps the original for recovery. A separate form builds three fields for SAP from the board dimensions and parameters. It can also read a DOCX technical sheet as suggestions that the engineer approves one by one.

For AI agents I built two skills. The first guides the engineer through the handover in Altium Designer: panel geometry, stencil, BOM and Pick&Place, and documentation. The second checks a finished package for a specific recipient. It compares ZIP archives by SHA-256 checksums, reads Gerber and NC Drill headers, checks machine files and returns a table of evidence with open checks.

## Outcome

Preparing production data follows one repeatable path. A package check before handover can be delegated to an agent, and the result is evidence to verify rather than a general opinion.

## My role

- analysing the PCB handover process and designing the checklists,
- implementing the app and the SAP data form,
- skills for Claude Code and Codex for the handover and package checks.
