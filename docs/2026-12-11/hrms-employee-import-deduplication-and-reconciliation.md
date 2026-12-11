# HRMS employee import deduplication and reconciliation

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Design safe employee import reconciliation using stable business identifiers, normalized email handling, duplicate detection, dry-run previews, row-level errors, and explicit create/update decisions. Cover idempotent retries, partial failure reporting, transactional boundaries, and audit evidence. Do not use names alone as unique keys.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
