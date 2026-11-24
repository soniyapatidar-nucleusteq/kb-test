---
type: Document
title: 'NG-96: Knowledge and Context'
description: 'Source: NG-96 Knowledge and Context Type: Story Status: In Progress
  The platform should understand an application beyond its code: documents, Jira issues,
  runbooks, release notes and engineers'' correc'
resource: null
tags:
- document
- jira
timestamp: '2026-11-24T05:59:36.530459'
---

# NG-96: Knowledge and Context

Source: NG-96

Knowledge and Context

Type: Story
Status: In Progress

The platform should understand an application beyond its code: documents, Jira issues, runbooks, release notes and engineers' corrections. It should show how well each part is understood, and let external AI tools query that knowledge safely.
Scope delivered
Contextual supplement input (F1.3): upload documents, including Word (.docx); read Jira issues and release notes as knowledge; attach documents and runbooks to the least-understood parts. Documents are linked automatically to the code they mention, and the links are redone after every rebuild. Knowledge documents have their own tables, full-text search, and no duplicates when the same text is uploaded twice.

Knowledge base configuration UI (F2.3): project Settings has a Connect Jira panel (token stored encrypted, every read recorded, errors explained in plain language) and a Publish knowledge bundle to GitHub panel (token entered in the panel, access test, one publish at a time).

Node serialization (F2.4): the knowledge bundle is built from the whole project (the full code graph plus every knowledge entity and document), with one document per node, and can be published to a GitHub repo after each build.

Application understanding dashboard and knowledge preview (F4.1, F4.2): a Knowledge Bundle tab to browse the bundle by service and part of the code; the code-map side panel shows a part's knowledge; a part's bundle document opens from the Observability graph; opening a part shows its details.

Understanding confidence score (F4.3): each part is scored on code coverage, documentation people wrote (the generated bundle doesn't count) and live traffic. Whole projects are ranked, least understood first, and the code map has a "Low confidence" toggle.

Human feedback loop (F4.4): engineers' corrections (flag, business context, changing an edge's type, removing an edge) are submitted as pending and approved or rejected by a reviewer. Approved corrections are re-applied after every rebuild, so they are never lost.

Agent query interface (F5.6): an MCP server (POST /mcp) with tools for finding parts, a part's context, searching documents and reading bundle files, plus GET /mcp/context. Both require a per-project API token, created from Settings; only a hash of the token is stored.

Docs: how to connect AI tools (docs/AGENT_ACCESS.md); how to add runbooks, Jira issues and teams; how to connect Jira and publish the bundle.

Acceptance criteria
Documents, Jira issues and release notes can be added and are linked to the code they mention

Jira connection and bundle publishing are configured from project Settings

The knowledge bundle covers the whole project and can be browsed in the UI

Each part has a confidence score, and low-confidence parts are marked on the code map

Corrections need approval and are kept after rebuilds

External AI tools can query a project over MCP/API only with a valid project token
