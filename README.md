# Project Control

An internal operations system connecting project stages, tasks, decisions,
client questions, reporting and knowledge workflows.

## Product surface

- Today view for current work and operational priorities.
- Stage and task management.
- Decision log and client-question workflow.
- Reporting, reminders and resource-cost views.
- Knowledge and AI-command interfaces.
- Read-only client portal boundary.
- Markdown status export.
- Operational scripts and n8n workflow definitions.

## Architecture

<p align="center">
  <img src="assets/system-map.svg" width="100%"
       alt="Project Control connects planning surfaces, an Express and Prisma data core, and evidence and client-facing outputs">
</p>

The repository contains both an API-backed architecture and local
normalization/fallback paths. This case does not claim that every frontend
surface is connected to the production API.

## Stack

**Frontend:** React 19, TypeScript, Vite  
**Backend:** Node.js, Express, Prisma  
**Data:** PostgreSQL  
**Automation:** n8n workflow definitions and operational scripts

## Verification snapshot

Verified from an isolated private-repository checkout on 31 July 2026:

- frontend production build — passed
- Prisma client generation — passed
- backend typecheck — passed
- backend build — passed
- production endpoint — HTTP 200

## Publication boundary

The production source remains private. A public case must use synthetic project
data and omit client names, workspace identifiers, financial data, tokens,
backup locations, host paths, production configuration and internal runbooks.

## Public evidence

This repository contains only the portfolio-safe system description and
architecture. It does not contain the private application source, production
configuration, customer data or operational backups.

[Rights and permitted use](RIGHTS.md)
