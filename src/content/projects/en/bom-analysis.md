---
title: BOM Analysis and Quoting for Production
summary: A web app that takes a customer BOM from import, through matching against the SAP Business One item master, to component pricing from offers, purchases and distributor prices fetched over APIs.
kind: company
year: 2026
role: Design, implementation and deployments
stack: [Python, FastAPI, PostgreSQL, MS SQL, SAP Business One, REST API, Docker, Caddy]
metric: { value: "6", label: "distributor APIs for prices and stock" }
results:
  - { value: "6", label: "distributor APIs for prices and stock" }
  - { value: "0", label: "writes to SAP — read-only" }
featured: true
order: 2
---

## Context

The quoting team at an electronics manufacturer prepares quotes from bills of materials (BOMs) that customers send in many formats.

## Problem

Every file has a different column layout. Each line has to be found in the ERP item master, checked for stock and purchase history, and then priced with current offers from several distributors. Doing this by hand is slow and error-prone.

## Solution

The app recognises the BOM sheet and columns in XLSX, XLS and CSV files and shows which columns it picked and why. It matches lines to the SAP Business One item master with a dedicated deterministic engine. The engine works on a snapshot taken from SAP read-only and uses manufacturer part numbers, catalogue numbers and pairs of related codes.

The component-pricing module gathers, for every line, supplier offers, recent goods receipts, supplier price lists and prices from six distributor APIs. Distributors are queried in parallel, with a time limit for each one. Only MPNs are sent to the APIs. Every line gets one of six plain statuses, such as “Priced”, “Choose a price” or “To clarify”, with a short reason. Quotes are saved as revisions and exported to Excel.

The app also has assembly quoting and quoting of cable harnesses from drawings (a separate case study). It supports sign-in and permissions, runs in Docker with PostgreSQL and HTTPS through Caddy, and ships as versioned releases.

## Outcome

Since the first stage in September 2026 the app has grown from an MVP to release 4.6. It covers the full path from a customer file to a component quote, without writing to the ERP.

## My role

- architecture, the matching engine and SAP Business One integration (read-only),
- distributor API integrations and the component-pricing module,
- Docker deployments, releases and documentation,
- working with AI agents (Claude Code, Codex) under shared repository rules.
