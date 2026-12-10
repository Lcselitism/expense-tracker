# Project Progress

## Project Overview

- Project: Shared Expense Tracker
- Target users: Groups of friends travelling together
- Target completion date: 6 January 2027

## Completed Stages

- [x] Stage 0 — Development environment
- [x] Git and GitHub setup
- [x] Stage 1 — Project definition
- [x] Stage 2 — Users and stakeholders
- [ ] Stage 3 — Requirements analysis
- [ ] Stage 4 — Scope and MVP

## Confirmed Product Decisions

### Account Management

- User registration is compulsory.
- All participants must have registered accounts.
- Financial records are associated with persistent user identities.
- Guest mode is deferred.

### Group Management

- Persistent groups containing multiple expenses.
- Two group roles: Group Leader and Regular Member.
- A group may have multiple Group Leaders.
- Every active group must have at least one Group Leader.
- Group Leaders cannot override financial approval requirements.
- Members cannot leave or be removed while they have
  outstanding financial obligations or pending financial requests.
- Groups cannot be deleted while outstanding financial
  obligations remain.

### Expense Management

- Flexible participants for individual expenses.
- Support for single and multiple payers.
- Expense creators, payers and participants are separate roles.
- Equal, itemised and manual expense splitting.
- Equal distribution of GST and service charges.
- Random but persistent allocation of rounding remainders.
- Expenses require approval from all financially affected members.
- Financial modifications and deletions require approval.
- Only one pending modification or deletion request per expense.
- Fully settled expenses are read-only.
- Current group members can view and flag group expenses.
- Settlement of disputed expenses is prevented until resolution.

### Repayment and Settlement

- Individual and accumulated expense settlements.
- Partial and full repayments.
- Debt simplification within groups.
- Repayments require confirmation from both parties.
- Pending repayments do not reduce outstanding balances.
- Confirmed repayment corrections require mutual approval.
- Overpayments are recorded as separate refund obligations.
- Refunds are excluded from ordinary debt simplification.
- No actual payment processing in the initial version.

### Currency Management

- SGD and JPY support with a fixed exchange rate.
- Display expenses in both supported currencies.

### Historical Records

- Preserve expense and repayment history.
- Preserve financial modification and deletion records.
- Former members retain authorised read-only historical access.
- Financial records must remain consistent after member departure
  or account deletion.

## Assumptions and Accepted Limitations

- Group members have an existing level of trust.
- Members communicate with one another to resolve disputes.
- Users are responsible for truthfully recording and confirming
  external monetary transfers.
- The application cannot independently verify bank transactions.
- The application does not enforce real-world debt repayment.
- Members may misuse expense flagging to delay settlement.
- Users may abandon their accounts without settling debts.
- Identifying multiple accounts belonging to the same person
  is outside the current scope.

## Outstanding Decisions

| ID | Issue | Description | Status |
| --- | --- | --- | --- |
| OD-01 | Expense share redistribution | Determine how remaining expense shares are redistributed when a participant changes their share or excludes themselves before confirmation. | Pending |
| OD-02 | Approval invalidation | Determine whether existing approvals become invalid when expense details are changed before final confirmation. | Pending |
| OD-03 | Group deletion | Determine whether groups containing pending or unconfirmed expenses and financial requests can be deleted. | Pending |
| OD-04 | Repayment allocation | Determine how group-level repayments are allocated across individual expenses and how settlement statuses are updated. | Pending |
| OD-05 | Historical access | Determine how expense corrections made after a member's departure affect their historical records and access. | Pending |
| OD-06 | Settlement corrections | Determine whether fully settled expenses become unsettled again when an associated repayment is corrected or cancelled. | Pending |
| OD-07 | Disputes and debt simplification | Determine how disputed expenses affect group-level debt simplification and repayment eligibility. | Pending |
| OD-08 | Duplicate repayments | Determine how duplicate repayment records can be distinguished from separate legitimate transfers of the same amount. | Pending |
| OD-09 | Currency conversion | Determine the base currency, conversion precision, rounding behaviour and supported settlement currencies. | Pending |
| OD-10 | Debt simplification | Determine the requirements and expected behaviour of the debt simplification algorithm. | Pending |
| OD-11 | Partial settlement modifications | Determine how existing repayments are accounted for when partially settled expenses are modified or deleted. | Pending |
| OD-12 | MVP feature selection | Determine which proposed features must be implemented before the target completion date. | Pending |
| OD-13 | Technology stack | Finalise frontend, backend, database and development technologies. | Pending |
| OD-14 | System architecture | Determine the overall architecture and responsibilities of system components. | Pending |

## Deferred Features

- Guest accounts and guest account conversion.
- Standalone expenses outside persistent groups.
- Automatic receipt scanning.
- Payment processing integration.
- Dynamic exchange rates.
- Additional currencies.
- Identification of multiple accounts belonging to the same person.

## Current Stage

Stage 3 — Requirements Analysis

## Next Actions

- [ ] Commit and push completed Stage 2 documentation.
- [ ] Create 03-requirements-analysis.md.
- [ ] Derive functional requirements from existing user stories.
- [ ] Define non-functional requirements.
- [ ] Extract and document business rules.
- [ ] Identify project constraints and assumptions.
- [ ] Define acceptance criteria for critical requirements.
- [ ] Review outstanding decisions relevant to requirements.
- [ ] Review and complete Stage 3.
- [ ] Proceed to Stage 4 — Scope and MVP.