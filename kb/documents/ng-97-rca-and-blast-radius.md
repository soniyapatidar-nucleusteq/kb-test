---
type: Document
title: 'NG-97: RCA and Blast Radius'
description: 'Source: NG-97 RCA and Blast Radius Type: Story Status: To Do When an
  incident happens, engineers should be told what most likely caused it, what else
  is affected, and how to fix and verify the fix, wi'
resource: null
tags:
- document
- jira
timestamp: '2026-11-30T20:23:47.921953'
---

# NG-97: RCA and Blast Radius

Source: NG-97

RCA and Blast Radius

Type: Story
Status: To Do

When an incident happens, engineers should be told what most likely caused it, what else is affected, and how to fix and verify the fix, with every claim backed by evidence. The platform does the analysis itself and uses Claude only to write the sentences.
Scope delivered
Evidence package: for each incident the platform collects the error line, stack trace, number of occurrences, errors on the calls that failed, any dependency that went silent or announced it was shutting down, past incidents, and what it could not check.

Cause ranking (F5.2): the platform ranks possible causes from the evidence and gives each a confidence level and a log type (infrastructure, application or pipeline).

Blast radius (F5.3): what is confirmed affected, what is at risk (code that calls the failing part but has no errors yet), and the cause, shown as a diagram.

Report writer: Claude writes the report, and every statement must cite an evidence item (E1, E2 …). A check afterwards removes statements with no citation and any names the evidence doesn't contain, and keeps the confidence within ±0.1 of the platform's ranking. If Claude isn't available, or its reply is unusable twice, a labelled template report is written instead.

Root Cause Analysis tab: new tab in Observability after Log Status. Each report has five sections: Probable cause, Impact, Evidence, Mitigation, Validation. The tab also has summary cards, filters and "Analyse a node". A link #rca=<incident> opens a report directly.

Validation and auto-close: an incident closes itself once the fix checks have held for 10 minutes.

Alerts (F5.1): a new incident sends one alert with its probable cause, the two evidence lines behind it and a link to the report, through Slack, PagerDuty or email. A call whose error share jumps (5× its 7-day level and over 20%, configurable per project) also alerts. RCA_ALERTS=off turns both off.

PR review (F5.4): the PR impact comment suggests reviewers, namely the teams that own the affected code.

Fixes: Claude calls were all failing because the configured model rejects temperature (the client now retries without it); the old RCA Engine page stayed on screen on every tab once opened.

Acceptance criteria
Every incident has a five-section RCA report in which every statement cites evidence

The blast radius separates confirmed-affected parts from at-risk parts

A template report is used when Claude isn't available

An alert goes out for each new incident and for error-rate jumps

An incident closes itself once its validation checks pass

The PR impact comment lists suggested reviewers
