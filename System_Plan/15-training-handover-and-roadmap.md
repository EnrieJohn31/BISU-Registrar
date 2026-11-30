# Part 15 — Documentation, training, handover and improvements

[Back to index](index.md) | [Previous](14-campus-deployment-and-operations.md) | [Next](16-supplier.md)

| Tracking field | Value |
|---|---|
| Plan status | Draft |
| Implementation | Local development quick-start guide available. Office manuals and operations handover pending |
| Validation | Training and handover acceptance not started |
| Deployment | Not deployed / not handed over |
| Owner | Project coordinator, office trainers and MIS support owner; names pending |
| Dependencies | Draft alongside Parts 03–12; finalize with Parts 13–14 |
| Updated | 2026-11-30 |

## Development quick-start guide

The [35-slide picture guide](../docs/BISU%20Registrar%20-%20How%20to%20Open%20and%20Use%20It.pptx) covers opening the local test system, signing in, managing client and staff records, and using account settings. Screenshots use demonstration data. Campus procedures and training acceptance still depend on office review.

## Deliverables

- Student/alumni guide: campus network access, identity linking, request submission, queue/check-in, payment instructions, tracking and claiming.
- Staff-assisted intake and kiosk quick guides with privacy/session-reset instructions.
- Registrar guide: verification, returned requirements, holds, processing, approval, release and corrections.
- Cashier guide: assessments, receipts, verification, discrepancies, adjustments and reconciliation.
- Admin/MIS manual: roles, provisioning, imports, configuration, deployment, worker operation, backups, restoration, monitoring and incidents.
- Developer reference: architecture, schema, states, permissions, module connections, test commands, build/release process and approved decisions.
- Training materials, attendance/competency records, support contacts and signed handover checklist.

## Implementation steps

1. Assign the campus project sponsor, service owners, technical owner and support contacts; involve the IT Thesis Coordinator and faculty/advisers as appropriate to the project arrangement.
2. Produce short task-based guides as each feature becomes stable, using sanitized screenshots and actual approved process wording.
3. Train office users on the complete handoff, including free/paid requests, returns, payment discrepancies, no-shows, representative claims and outages.
4. Train MIS on a real isolated restore exercise, controlled deployment and role/account recovery.
5. Run a limited campus pilot with agreed scope and support coverage; record feedback, issues and reconciled office results.
6. Hand over repository access, deployment knowledge, template/fee ownership and secret recovery through approved secure channels. Never put passwords in manuals or this folder.
7. Agree maintenance ownership, release/change process, escalation path and periodic access/backup review.
8. Settle repository custody and code ownership (D21). The repository currently lives under a team member's personal GitHub account (EnrieJohn31/BISU-Registrar). Before handover, agree who owns the code and repository, such as a BISU- or MIS-controlled GitHub organization. Transfer it with full history, confirm visibility and licensing/IP terms with the adviser and MIS, and rotate any deployment credentials.

```mermaid
flowchart LR
    DOC["Manuals and<br/>developer reference"] --> TR["Training and<br/>competency records"]
    TR --> PI["Limited pilot<br/>with support"]
    PI --> HO[Signed handover]
    REP["Repository and secrets<br/>custody transfer, D21"] --> HO
    HO --> MA["Maintenance owner<br/>and change process"]
```

## Handover acceptance

- [ ] Every expected output in the brief is implemented or explicitly deferred by a recorded decision.
- [ ] Registrar and Cashier users can complete assigned tasks without developer intervention.
- [ ] MIS can deploy, operate, restore and diagnose the system using the runbook.
- [ ] Support responsibility continues after student/thesis-team turnover.
- [ ] Repository, CI and secrets are under the agreed institutional owner (D21).
- [ ] Known limitations and accepted defects have owners and next actions.
- [ ] Manuals match the actual deployed revision and internal hostname.
- [ ] The index, release ledger and change log reflect actual completion and deployment evidence.

## Optimization and future work candidates

These are suggestions, not approved initial scope:

| Candidate | When to consider | Required decision |
|---|---|---|
| Official student-system integration | Import maintenance becomes burdensome | Authorized interface, data owner and reconciliation design |
| WebSocket queue updates | Measured polling load or latency becomes material | Infrastructure/support cost and recovery behavior |
| Cached report aggregates | Measured reporting queries exceed agreed targets | Refresh rules, historical correctness and reconciliation |
| Additional approved templates | Offices validate initial generated outputs | Template/signatory ownership |
| Payment gateway integration | Campus authorizes a separate electronic collection process | Accounting, connectivity, provider and security requirements |
| Off-campus access | Institution requests it as a later expansion | New hosting/network, identity, exposure and support review |
| Multi-campus deployment | A formal expansion is approved | Data segregation, office scope and operational ownership |
| Supplier self-service view | Suppliers need to see their own score/status | Supplier accounts, off-campus access and disclosure rules ([Part 16](16-supplier.md)) |
| Supplier list for other offices | Another office wants the Part 16 supplier list | Office owner, criteria and permissions for that office |
| External document verification | Employers or agencies need to check a certification's control number or QR code | Off-campus access, disclosure rules and DPO review; conflicts with LAN-only (C04) |
| Online appointment scheduling | Queue data shows long waits at peak periods | D06 policy and campus capacity |

## Completion evidence

Pending approved manuals, training dates/participants, pilot report, named support owner and handover acknowledgment. Development is not complete merely because source code has been delivered.
