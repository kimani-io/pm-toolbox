# Governance and RACI

**Use it:** at the start of any project with more than one team or a real budget. Revisit when people change.
**Goal:** everyone knows who decides what, how often we meet, and where issues go when they get stuck.

## Meeting rhythm

| Forum | Who | How often | Purpose | Output |
|---|---|---|---|---|
| Daily stand-up | Delivery team | Daily, 15 min | Progress and blockers | Blockers assigned |
| Weekly project review | PM, workstream leads | Weekly, 45 min | Plan, risks, actions | Updated status report |
| Steering committee | Sponsor, senior stakeholders, PM | Monthly | Decisions, funding, escalations | Decisions logged |
| Change board | Sponsor, PM, product owner | As needed | Approve or reject changes | Signed CRs |

## Escalation path

1. **Team level:** resolve within 2 working days.
2. **Project manager:** resolve within 1 week, or escalate.
3. **Steering committee:** decision at the next meeting, or by email if urgent.

Escalate straight to the sponsor if a decision could move go-live, change the budget by more than 5%, or create a compliance risk.

## RACI (example: software rollout)

R = Responsible (does it) · A = Accountable (signs off) · C = Consulted · I = Informed

| Activity | Sponsor | PM | Product owner | Tech lead | Ops lead | Compliance |
|---|---|---|---|---|---|---|
| Approve business case | A | R | C | C | C | C |
| Define requirements | I | C | A/R | C | C | C |
| Build and test | I | A | C | R | I | I |
| Compliance review | I | C | C | C | I | A/R |
| Train users | I | A | C | I | R | I |
| Go / no-go decision | A | R | C | C | C | C |
| Handover to operations | I | A | C | R | R | I |

## Decision log

| # | Date | Decision | Made by | Notes |
|---|---|---|---|---|
| D01 | Week 2 | Phased rollout by region, not big bang | Steering | Lowers adoption risk |
| D02 | Week 6 | Defer reporting dashboard to phase 2 | Change board | See CR-004 |
