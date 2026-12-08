---
title: Quoting cable harnesses from technical drawings
summary: A module that turns harness drawings in PDF or photos into a checked bill of materials in Excel. Reading runs locally with OCR, and analysis with an AI model can be switched on as an option, with cost control.
kind: company
year: 2026
role: Design and implementation
stack: [Python, FastAPI, Tesseract OCR, PyMuPDF, Claude API, OpenAI API, PostgreSQL, Docker]
metric: { value: "PDF → XLSX", label: "from a harness drawing to a bill of materials" }
results:
  - { value: "PDF → XLSX", label: "from a harness drawing to a bill of materials" }
  - { value: "2", label: "AI providers with failover" }
order: 20
---

## Context

The harness department of an electronics manufacturer quotes requests from customers' technical drawings. Drawings arrive as PDFs, scans or photos, and the list of wires, connectors, terminals and sleeves had to be retyped by hand.

## Solution

The module accepts a batch of PDF, JPG and PNG files. It first straightens pages without a text layer: it corrects skew and, where needed, a 90°, 180° or 270° rotation. Local OCR then reads the material tables, tolerating gaps in table lines and single-character errors in headers. The result is a bill of materials for one harness, grouped, with quantities and units.

A validator reports errors, questions and notes. The operator corrects data in a keyboard-driven table, and the drawing preview zooms to where the active cell came from. The approved Excel file can be downloaded only once every open item is resolved. Before that, a draft with a list of questions for the customer is available.

Analysis with an AI model can be switched on separately. Anthropic is the default provider, and OpenAI takes over when funds run out or a key is invalid. The program, not the model, computes reading confidence, and an AI result never becomes confirmed on its own. Every call goes into a cost register with tokens, the amount in USD and PLN, and a monthly limit. A benchmark tool measures reading quality on private drawings, including scanned, skewed and rotated variants.

## Outcome

The module is part of the BOM analysis and quoting app. Local reading remains the reference. AI analysis is switched on deliberately, with a cost limit and a human decision on every uncertain line.

## My role

- designing the flow from drawing to approved Excel file,
- image processing, OCR and data validation,
- AI model API integration, the cost register and limits,
- a reading-quality benchmark and operator documentation.
