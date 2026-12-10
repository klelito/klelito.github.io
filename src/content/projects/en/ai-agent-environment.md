---
title: A working environment for AI agents
summary: Custom skills, shared repository rules and access boundaries for Claude Code and Codex. Every change goes through a branch, tests, my review and a pull request, and agents never get passwords or write access to production databases.
kind: company
year: 2026
role: Design and upkeep of the environment
stack: [Claude Code, Codex, T3 Code, Agent skills, MCP, Git worktrees, GitHub PRs, SSH, Python]
metric: { value: "9", label: "custom skills for Claude Code and Codex" }
order: 11
---

## Context

At an electronics manufacturer I develop several applications in parallel: the technical team platform, the BOM quoting app, an ERP database catalogue and tools for HR. Most of this work is done with AI agents. I needed them to work consistently and without access to data, passwords or systems they should not touch.

## Solution

Every repository has a shared rules file for Codex and Claude Code. It describes how to work, the test commands, access boundaries and the release path. Changes go through a specification, a plan, implementation on separate branches and worktrees, review and a pull request. I am responsible for every change: I read the diff, run the tests and only then approve the pull request. I work in T3 Code with models from different providers.

I built nine custom skills:

- **PCB production handover and package checks** in Altium Designer, with a script that compares archives by SHA-256 checksums,
- **mail review for open RFQs** — the list of requests from the platform, related Outlook threads, a summary and an urgency rating, read-only, with the rule that e-mail content is data, not instructions,
- **ERP database documentation** — the table catalogue and a read-only query gateway for other projects,
- **deployments** of two applications to test and production servers, and work on a Linux server in a shared terminal the user can watch.

The boundaries are written into the rules and the tools. Agents never get database passwords: the user types them in their own terminal. Database accounts are read-only. A production deployment requires an approved version and a confirmation. In the repository of a production application, an additional guard blocks agents from secrets and protected branches.

## Outcome

Agents follow the same rules in every project, and repetitive tasks have documented, verifiable procedures. This setup made frequent releases of the technical team platform and the quoting app possible while several projects were in progress.

## My role

- designing the working rules and access boundaries for agents,
- building and maintaining skills for Claude Code and Codex,
- organising work in branches and worktrees,
- reviewing and approving changes before release.
