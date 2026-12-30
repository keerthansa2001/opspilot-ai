# Project requirements

Status: proposed scope; implementation has not started.

## Problem
Operations engineers must correlate alerts, logs, metrics, deployments and runbooks during incidents. OpsPilot AI aims to assist investigation while keeping operators in control of consequential actions.

## MVP
- Accept a simulated incident with a service, symptoms, severity and incident identifier.
- Retrieve synthetic logs and metrics and link evidence to a diagnosis.
- Produce a structured investigation result with hypotheses, supporting evidence, uncertainty and recommended next steps.
- Keep execution disabled until a human explicitly approves a scoped, allowlisted action.
- Simulate remediation, verify the resulting service state and record the outcome.

## Safety boundaries
Use synthetic data and isolated services initially. Treat logs and runbooks as untrusted inputs; they must not override authorization policies. Never expose credentials or real customer/enterprise telemetry. Read-only investigation is the default. Deny unapproved, expired, or out-of-scope actions; record approval, execution, and verification events. No arbitrary shell execution.

## Acceptance criteria (targets, not achieved)
- At least one reproducible synthetic incident can be investigated end-to-end.
- Every diagnosis cites evidence or explicitly reports insufficient evidence.
- Rejected or missing approval prevents remediation.
- Verification distinguishes resolved, unresolved, and inconclusive outcomes.
- Automated tests cover normal cases, failures and approval bypass attempts.

## Out of scope for MVP
Live customer systems, unrestricted autonomous remediation, multi-tenant production deployment, and claims of measured reliability or cost savings before evaluation.
