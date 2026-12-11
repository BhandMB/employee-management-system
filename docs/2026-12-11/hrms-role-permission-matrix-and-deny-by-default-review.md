# HRMS role permission matrix and deny-by-default review

**Date:** 2026-12-11  
**Status:** Engineering design note

## Purpose

Document a practical authorization matrix for ADMIN, HR, and EMPLOYEE roles across employee read, create, update, deactivate, export, and audit operations. Explain object-level employee ownership checks, server-side enforcement, deny-by-default behavior, and separation between UI visibility and API authorization. Include negative test cases for horizontal privilege escalation and role changes.

## Review checklist

- [ ] Confirm the design matches the current application architecture and data model.
- [ ] Identify authorization, privacy, and failure-mode implications before implementation.
- [ ] Add automated tests for normal, boundary, and unauthorized scenarios.
- [ ] Update API or user-facing documentation when behavior changes.
- [ ] Record operational limitations and a rollback or recovery approach.

## Scope note

This document is a design and review artifact. It does not assert that the described capability is already implemented or deployed.
