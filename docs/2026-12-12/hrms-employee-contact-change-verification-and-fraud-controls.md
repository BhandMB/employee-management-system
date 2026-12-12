# HRMS employee contact change verification and fraud controls

**Date:** 2026-12-12  
**Document type:** Engineering design and review note

## Objective

Design a controlled workflow for changes to employee email, phone, and emergency contact details. Specify identity verification, confirmation to the old channel where appropriate, notification, cooldown or escalation for risky changes, audit history, and safe recovery when the old channel is unavailable.

## Engineering review checklist

- [ ] Validate assumptions against the repository's actual implementation and data model.
- [ ] Identify security, privacy, authorization, and operational failure modes.
- [ ] Define automated tests for expected, boundary, concurrent, and unauthorized behavior.
- [ ] Document observability, recovery, and rollback expectations where relevant.
- [ ] Keep implementation status explicit; do not describe a proposal as an existing feature.

## Scope and status

This file records design guidance for future implementation and review. It does not claim that the described controls or capabilities are currently implemented or deployed.
