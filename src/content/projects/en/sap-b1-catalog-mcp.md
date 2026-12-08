---
title: SAP Business One database catalogue and an MCP server for agents
summary: Documentation of the ERP database for people and AI agents, a read-only query gateway, and an MCP server with employee sign-in through Microsoft Entra ID for an agent in Copilot Studio.
kind: company
year: 2026
role: Design and implementation
stack: [Python, MS SQL, SAP Business One, MCP, Microsoft Entra ID, Microsoft Graph, Copilot Studio, pytest]
metric: { value: "779", label: "automated tests, 42 of them for the MCP server" }
results:
  - { value: "2,776", label: "tables in the database structure catalogue" }
  - { value: "779", label: "automated tests" }
  - { value: "0", label: "writes to the database — read-only" }
order: 18
---

## Context

More and more tools at an electronics manufacturer use SAP Business One data: reports, quoting apps and AI agents. Every new query meant working out again where the ERP stores a document, how tables join and what codes mean. At the same time, agents could not be given unrestricted access to the database.

## Solution

The `b1spec` tool builds a catalogue for people and agents from a snapshot of the database structure. Every table has its own page with columns, keys and indexes. The page also shows fill rates, date ranges, code values with their counts and verified relations. Usage statistics of saved queries never reveal the query text. A priority queue shows which tables to describe next. User-field values enter the catalogue only after a human review.

Live data is available through a query gateway. The password is typed once at start-up and stays only in process memory. A guard lets through single `SELECT` queries only. It rejects `SELECT *`, sensitive columns, and passwords or tokens. Other projects use the catalogue and the gateway through an agent skill.

For an agent in Copilot Studio I built an MCP server with employee authorisation in Microsoft Entra ID. It uses the On-Behalf-Of flow and checks group membership through Microsoft Graph. It offers two profiles, planner and analyst, with reports on planned and issued components for production orders. Queries are built only from allowed sources, fields and joins, with values passed as parameters. Every request has an ID in the log.

## Outcome

The catalogue covers 2,776 tables and 173 views, 775 of which hold data. All 779 project tests pass, including 42 MCP server tests that were also run after installing the package in a clean environment. The server is ready for acceptance in the company's test environment with two employee accounts.

## My role

- design and implementation of the catalogue, the gateway and the query guard,
- the MCP server with Entra ID authorisation and deployment documentation for administrators,
- a skill that lets agents in other projects use the catalogue,
- testing and a data-privacy review.
