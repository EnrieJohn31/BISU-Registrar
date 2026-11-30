# BISU Registrar — System Plan and Progress Tracker

**Project:** Integrated Registrar–Cashier Document Request, Queuing, and Transaction Management System for Bohol Island State University – Balilihan Campus.

**Last updated:** 2026-11-30 · **Current stage:** M1 development (Part 04 and completed waiting-work slices in [release PR #11](https://github.com/EnrieJohn31/BISU-Registrar/pull/11), publication authorized by C18; campus deployment pending) · **Current focus:** work that can proceed while office answers are pending (C11); UI improvements DEV-9 (C19) published through PR #12 (C21) · **Next development task:** approve the Part 05 slice 1 design, then DEV-6. Later slices retain their scoped approval and office gates · **Where to pick up:** [handoff.md](handoff.md)

This is the navigation and status source for the project. Each part contains the features to build, implementation steps, connections to other modules, acceptance criteria and evidence to collect. Drafting a plan does not mark its features implemented, tested or deployed.

## Confirmed project direction

- Extend the existing Laravel 13 + Vue 3/Inertia + TypeScript + Tailwind CSS/shadcn-vue application.
- **Host on BISU's local campus network. “Online” means browser access on approved BISU LAN/Wi-Fi.** Public Internet hosting and off-campus access are outside the initial scope.
- Support campus-network self-service and on-campus assisted/kiosk use, delivered in phases.
- Initially use a verified student/alumni list maintained/imported by authorized staff.
- Preserve the existing application foundation and document changes, checks and optimization suggestions.

## Plan at a glance

Who uses which module, and how a request moves between offices:

```mermaid
flowchart TB
    subgraph People["People on BISU LAN / Wi-Fi"]
        direction LR
        CL[Students and alumni] ~~~ RS[Registrar staff] ~~~ CS[Cashier staff] ~~~ AD[Admin and MIS]
    end
    subgraph Flow["Request flow"]
        direction LR
        PO["Portal and intake<br/>06"] --> QU["Queue<br/>07"] --> RW["Registrar<br/>08"]
        RW -->|endorse paid request| CW["Cashier<br/>09"]
        CW -->|financial clearance| RW
        RW --> DG["Documents<br/>10"] --> RT["Release and tracking<br/>11"]
    end
    subgraph Support["Supporting modules"]
        direction LR
        AC["Accounts, roles, audit<br/>03"] ~~~ RP["Reports<br/>12"] ~~~ VN["Supplier list<br/>16"]
    end
    subgraph Store["Campus storage, backed up"]
        direction LR
        DB[(MySQL)] ~~~ FS[(Private files)]
    end
    People --> Flow
    People --> Support
    Flow --> Store
    Support --> Store
```

| Who | Uses |
|---|---|
| Students and alumni | Portal (06), queue tickets (07), tracking and claiming (11) |
| Registrar staff | Queue counters (07), Registrar workspace (08), documents (10), release (11), supplier list (16), reports (12) |
| Cashier staff | Cashier queue (07), Cashier workspace (09), collection reports (12) |
| Admin and MIS | Accounts and roles (03), deployment and backups (14) |

Every module stores data in MySQL. Generated documents and attachments go to private files.

Build order by milestone. Each row must be working before the next row goes live:

```mermaid
flowchart TB
    subgraph M01["M0–M1 Foundation"]
        direction LR
        P00[00 Baseline] --> P01[01 Workflow] --> P02[02 Data model] --> P03[03 Accounts and audit]
        P03 --> P04[04 Client records]
        P03 --> P05[05 Services and fees]
    end
    subgraph M2["M2 First transaction"]
        direction LR
        P06[06 Portal and intake] --> P07a[07 Basic queue] --> P08[08 Registrar] --> P09[09 Cashier]
    end
    subgraph M3["M3 Full scope"]
        direction LR
        P10["10 Documents<br/>minimal path in M2"] --> P11["11 Release and tracking<br/>minimal path in M2"] --> P12[12 Reports]
        P07b[07 Kiosk and display] ~~~ P16[16 Supplier list]
    end
    subgraph M45["M4–M5 Acceptance"]
        direction LR
        P13[13 Testing and UAT] --> P14[14 Deployment] --> P15[15 Handover]
    end
    M01 --> M2 --> M3 --> M45
```

Part 16 technically needs only Parts 02–03, but is scheduled after M2 by decision C07. Iterations, decision gates and target dates are in [94](94-team-schedule-and-risks.md).

## Where we are now

| Area | Current status | Evidence |
|---|---|---|
| Laravel/Vue/Docker foundation | Implemented, repository published and verified for development | [Part 00](00-current-baseline.md), [existing setup report](../SETUP-VALIDATION.md) |
| Latest local foundation validation | DEV-10 with the merged Dependabot lockfile at `7b38006`: 180 tests / 1,105 assertions, build, frontend/browser TypeScript and PHP checks passed on 2026-11-30. DEV-9: 136 browser checks passed | [DEV-9 validation](../docs/DEV-9-UI-REFRESH.md#validation); [release evidence / GitHub checks](../docs/RELEASE-2026-10-18.md); [historical foundation/CI report](../docs/FOUNDATION-VALIDATION.md) |
| Current local runtime | Normal loopback development restored 2026-11-01 (`lan-preview.ps1 -Stop`): seven services, Vite running at localhost:5178. Worker/scheduler/Mailpit validated | [Runtime](handoff.md#runtime-and-watch-outs); [DEV-2 validation](../docs/DEV-2-BACKGROUND-SERVICES.md); [DEV-3 isolation evidence](../docs/DEV-3-BROWSER-REGRESSION.md) |
| Optional phone preview | OPS-1: `start-lan.cmd` / `lan-preview.ps1` detects the current LAN address and prints links; `-Links` shows running bindings. Owner confirmed the phone login page (2026-10-18) and reported the phone test done (2026-11-01); device/browser versions and a second-laptop check not recorded | [Phone access instructions](../docs/LAN-PHONE-PREVIEW.md) |
| Saved browser regression | DEV-3: 34 cases × four Chromium viewport/theme projects passed; full-history visual follow-up complete; local branch `test/browser-regression-2026-10-18` | [Design, case map and validation](../docs/DEV-3-BROWSER-REGRESSION.md) |
| Shared/browser branding | DEV-8: campus-hosted BISU seal, local browser icons and exact stray-file cleanup on `feat/bisu-branding-2026-10-18`; 136 browser checks plus six navigation captures reviewed | [Source, design and validation](../docs/DEV-8-BISU-BRANDING.md) |
| UI refresh | DEV-9 (C19): navy and gold theme from the seal, rebuilt welcome/sign-in pages, phone card lists, dashboard shortcuts and client totals, shared page header, empty states, skip link; merged into `main` through [PR #12](https://github.com/EnrieJohn31/BISU-Registrar/pull/12) (C21, `a273f3d`); owner approved the look 2026-11-02 | [Design and validation](../docs/DEV-9-UI-REFRESH.md) |
| Development two-factor email | DEV-10 (C22): "Email me the code" sends the current authenticator code to Mailpit, only when `APP_ENV=local`; TOTP stays the factor. Pushed on branch `feat/dev-two-factor-email-2026-11-01` (C23), not merged | [Design and validation](../docs/DEV-10-DEV-TWO-FACTOR-EMAIL.md) |
| PDF technical spike | DEV-4: 12 combinations / 36 renders / 19 reviewed pages; provisional Dompdf choice on `spike/pdf-renderers-2026-10-18`. No app integration or document lifecycle | [Method, results and remaining gates](../docs/DEV-4-PDF-RENDERERS.md) |
| Development background services | DEV-2 database queue worker, scheduler and Mailpit test inbox included in release PR #11 | [Design and validation](../docs/DEV-2-BACKGROUND-SERVICES.md) |
| Accounts, roles and audit trail | Part 03 slice 1 + browser fixes merged in [PR #7](https://github.com/EnrieJohn31/BISU-Registrar/pull/7), `fa2246a`; office UAT/campus deployment pending | [Part 03 implementation record](03-accounts-permissions-and-audit.md#slice-1-implementation-record) |
| Client records | Part 04 slice 1 with follow-up QA fixes included in release PR #11; campus deployment pending | [Part 04 implementation record](04-client-records-and-imports.md#slice-1-implementation-record), [follow-up QA](../docs/PART-04-QA-2026-10-18.md) |
| Registrar/Cashier business modules | Not started | Part 03 account foundation and Part 04 client records (slice 1) implemented; services, requests, queues and payments not implemented |
| Planning documentation | Draft reviewed 2026-10-17; gaps filled and diagrams added; needs team and process-owner review | [Plan review](93-plan-review.md); [change log](92-planning-change-log.md) |
| Campus staging | Not deployed / no deployment recorded | [Deployment register](14-campus-deployment-and-operations.md) |
| Campus production | Not deployed / no deployment recorded | No internal production URL, release revision or deployment approval recorded |

The configured developer URL is `http://localhost:8085`. It is not a BISU network production address. The campus hostname and network access details remain to be assigned by MIS.

## Part-by-part navigation

| Part | Plan / feature area | Implementation | Validation | Deployment |
|---|---|---|---|---|
| 00 | [Current application baseline](00-current-baseline.md) | Foundation and repository tooling implemented/published | Local checks and GitHub CI passed: 40 tests / 138 assertions | Local verified only |
| 01 | [Requirements and shared workflow](01-requirements-and-workflow.md) | Not started; plan draft | Office review pending | Not deployed |
| 02 | [Architecture and data model](02-architecture-and-data-model.md) | Not started | Not started | Not deployed |
| 03 | [Accounts, permissions, privacy and audit](03-accounts-permissions-and-audit.md) | Slice 1 implemented and merged (PR #7, `fa2246a`) | Slice 1: 97 tests / 498 assertions, MySQL smoke, browser QA and GitHub CI passed | Not deployed |
| 04 | [Verified client records and imports](04-client-records-and-imports.md) | Slice 1 + follow-up fixes in release PR #11; slices 2 (imports) and 3 (linking) design only | 136 saved browser checks, full-history paging/audit privacy; DEV-1 MySQL: 45 tests / 394 assertions. Custodian acceptance pending | Not deployed |
| 05 | [Services, requirements and fees](05-services-requirements-and-fees.md) | Slice 1 design drafted 2026-10-18 (DEV-5), awaiting owner approval; not built | Not started | Not deployed |
| 06 | [Campus portal and assisted intake](06-portal-and-request-intake.md) | Not started | Not started | Not deployed |
| 07 | [Queues, counters, display and kiosk](07-queues-counters-and-kiosk.md) | Not started | Not started | Not deployed |
| 08 | [Registrar workspace](08-registrar-workspace.md) | Not started | Not started | Not deployed |
| 09 | [Cashier and payment control](09-cashier-and-payment-control.md) | Not started | Not started | Not deployed |
| 10 | [Document generation and approval](10-document-generation-and-approval.md) | Isolated DEV-4 renderer spike complete locally; document module not started | Synthetic comparison passed; D08 actual-template/font/printer and workflow acceptance pending | Not deployed |
| 11 | [Release, tracking and notifications](11-release-tracking-and-notifications.md) | Not started | Not started | Not deployed |
| 12 | [Reporting and analytics](12-reporting-and-analytics.md) | Not started | Not started | Not deployed |
| 13 | [Testing and campus acceptance](13-testing-and-campus-acceptance.md) | Saved client-record browser suite implemented locally; integrated workflows/office UAT pending | 136 Chromium checks and foundation 174 tests / 1,055 assertions passed (DEV-9, 2026-11-01); physical devices and campus acceptance pending | Not deployed |
| 14 | [Campus deployment and operations](14-campus-deployment-and-operations.md) | Dev Docker + DEV-2 worker/scheduler/test inbox local; campus operations pending | Dev service validation recorded; production/restore/rollback checks pending | Not deployed |
| 15 | [Training, handover and improvements](15-training-handover-and-roadmap.md) | Manuals/training not started | Not started | Not handed over |
| 16 | [Registrar supplier list and performance points](16-supplier.md) | Not started; scope confirmed (C07), build after M2 | Not started | Not deployed |

## Supporting references

- [Handoff](handoff.md) — the current state, next steps, blockers and open questions; rewritten after every completed part.
- [Repository foundation validation](../docs/FOUNDATION-VALIDATION.md) - repository, local checks and CI evidence.
- [Part 04 slice 1 validation](../docs/PART-04-SLICE-1-VALIDATION.md) - automated, MySQL, race and browser evidence for client records.
- [Part 04 follow-up QA](../docs/PART-04-QA-2026-10-18.md) - full-history pagination, restricted reasons and regression checks.
- [DEV-2 development background services](../docs/DEV-2-BACKGROUND-SERVICES.md) - worker/scheduler/test inbox design, checks and boundaries while office answers are pending.
- [DEV-3 saved browser regression](../docs/DEV-3-BROWSER-REGRESSION.md) - isolated fixtures, 34-case mapping, viewport/theme checks and completed history visual follow-up.
- [DEV-8 BISU branding](../docs/DEV-8-BISU-BRANDING.md) - verified seal source, local sidebar/browser icons, reproducible asset generation and cleanup evidence.
- [DEV-9 UI refresh](../docs/DEV-9-UI-REFRESH.md) - BISU colour tokens, public pages, phone-friendly lists, dashboard shortcuts/totals and accessibility fixes.
- [DEV-10 development two-factor email](../docs/DEV-10-DEV-TWO-FACTOR-EMAIL.md) - local-only "Email me the code" to Mailpit, boundaries and validation.
- [DEV-4 PDF renderer comparison](../docs/DEV-4-PDF-RENDERERS.md) - isolated offline fixtures, result matrix, provisional renderer choice and remaining template/printer gates.
- [Requirements checklist (PDF)](requirements.pdf) — version 2 (18 October 2026): 37 plain-language items grouped by office, each with the reason and a made-up example answer, plus the six to get first; editable source [requirements.html](requirements.html).
- [Baseline observation kit (PDF)](baseline-kit.pdf) — 7 A4 pages to measure how the offices work today (arrivals, waiting, service and turnaround), with a permission form and [CSV templates](baseline-templates/README.md); editable source [baseline-kit.html](baseline-kit.html).
- [Work while waiting](97-work-while-waiting.md) — low-rework tasks for development, thesis, office preparation and deployment readiness until the office answers arrive.

- [Original project concept brief](project-concept-brief.md) — preserved source, followed by confirmed scope clarification.
- [Decisions and open questions](90-decisions-and-open-questions.md) — confirmed choices, proposed defaults and office decisions still needed.
- [Requirement traceability](91-requirement-traceability.md) — where each objective, module and output is planned and checked.
- [Planning change log](92-planning-change-log.md) — changes to scope, assumptions and documentation.
- [Plan review 2026-10-17](93-plan-review.md) — gaps found, what changed and the team's check-off list.
- [Team, schedule and risks](94-team-schedule-and-risks.md) — roles, iterations, decision gates, thesis checkpoints, Definition of Done, risk register.
- [Office interview checklist](95-office-interview-checklist.md) — questions per office mapped to open decisions, and documents to request.
- [Glossary](96-glossary.md) — terms and abbreviations.
- [New-part template](99-part-template.md) — use when adding a future module or work package.

## Delivery sequence and milestones

Part numbers are navigation order; dependencies determine implementation order. Permissions/audit and module tests are built throughout, not postponed to the end.

| Milestone | Parts / scope | Exit condition | State |
|---|---|---|---|
| M0 — Development foundation | 00 | Starter app and setup checks | Local checks and GitHub CI passed on 2026-10-16 |
| M1 — Agreed rules and secure data foundation | 01–05 | Reviewed workflow; roles, verified client linkage/import and catalog implemented/tested | Planned |
| M2 — First integrated office transaction | 06–09; minimal approved output/release path from 10–11 | Campus portal + assisted intake; free and paid requests traverse both offices without bypasses | Planned |
| M3 — Complete functional scope | Remaining 07, 10–12; 16 | Kiosk/display, approved template set, tracking/release, notifications, all required reports and the Registrar supplier list validated | Planned |
| M4 — Campus staging acceptance | 13–14; manuals from 15 | UAT, LAN-only tests, security checks, restore/rollback and office sign-off | Planned |
| M5 — Campus production and handover | 14–15 | Actual deployment evidence, pilot reconciliation, training and support ownership | Planned |

M2 is an integration milestone, not the complete concept-brief delivery. M3 covers the remaining agreed functional scope. Training material is drafted during development. No calendar commitment is assigned until scope, staff availability and equipment are confirmed.

## Status rules

| Dimension | Allowed values / meaning |
|---|---|
| Plan | Draft → Reviewed → Approved; approval requires named owner/date/evidence |
| Implementation | Not started → In progress → Implemented; use Blocked with exact dependency, or Deferred only with a recorded decision |
| Validation | Not started → In progress → Passed / Failed; Partially passed when failures or unexecuted cases remain |
| Deployment | Not deployed → Local verified → Campus staging → Campus production; record revision, URL, date and evidence per environment |

For governance/manual work, use Reviewed/Accepted rather than inventing a code deployment. A module may be implemented and still not deployed. Never mark production deployed based on a Docker build, local test or screenshot alone.

## How to update this tracker after each work session

1. Open the relevant part and complete only the checklist items actually finished.
2. Record changed files/migrations, implementation revision, test commands/results, unresolved issues and next action in that part.
3. Update that part's metadata and the corresponding row above in the same change.
4. Add scope/rule changes to the decision register and change log; update any affected downstream plans.
5. For deployments, update Part 14's release ledger and the environment status above with the exact deployed revision and evidence.
6. Record failures honestly, including a named owner or proposed next step. Do not include passwords, real student records, private documents or secret values.

## Immediate next actions

What to do next, what is blocked, and which questions are open are kept in one place: [handoff.md](handoff.md). It is rewritten after every completed part, and the dated history is in the [change log](92-planning-change-log.md).

The original planning delivery changed documentation only. Repository preparation on 2026-10-16 adds development tooling, CI and LAN-safe font handling; business feature implementation remains a separate scoped task.

## Published baseline

Repository: https://github.com/EnrieJohn31/BISU-Registrar. Tested foundation revision: 84db53477d2fb22492b1d6789c072c7e7c87f746. [Passing clean-checkout CI](https://github.com/EnrieJohn31/BISU-Registrar/actions/runs/38878033808). Later documentation-only publication does not implement or deploy business features.
