# Scope and MVP Definition

## 1. MVP Objective

The objective of the first iteration is to develop a working prototype of the Shared Expense Tracker, focusing primarily on accurate, fair and convenient expense splitting.

The application should allow registered users to create groups, record shared expenses, select expense participants, calculate individual expense shares and view the resulting financial obligations.

The first iteration is targeted for completion by 31 January 2027.

This deadline represents the delivery of the first working prototype rather than the completion of the entire application. Advanced features may be introduced in subsequent iterations.

The initial implementation shall prioritise:

- Financial calculation accuracy.
- Expense splitting functionality.
- Ease of use.
- Persistent financial records.
- Essential authentication and authorisation.
- Maintainability and future extensibility.

The complete product vision remains documented in `03-requirements-analysis.md`.

## 2. Feature Prioritisation

### 2.1 Prioritisation Method

MoSCoW prioritisation is used to classify features according to their importance to the first iteration.

- **Must Have (M):** Essential for the first working prototype.
- **Should Have (S):** Valuable features to implement if the essential functionality is completed.
- **Could Have (C):** Optional enhancements if sufficient development time remains.
- **Won't Have (W):** Excluded from the first iteration and considered for future releases.

### 2.2 Account Management

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-001 | User registration and authentication | FR-001, FR-002 | M | Required to identify users and protect financial records. |
| F-002 | Account information management | FR-003 | C | Basic registration and authentication are sufficient initially. |
| F-003 | Account deactivation | FR-004 | W | Introduces additional account lifecycle complexity. |
| F-004 | Account deletion workflow | FR-005 | W | Requires additional financial record retention and account lifecycle rules. |

### 2.3 Group Management

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-005 | Persistent group creation | FR-006 | M | Required to organise related expenses. |
| F-006 | Group Leader and Regular Member roles | FR-007, FR-089 | M | Establishes basic administrative permissions. |
| F-007 | Group invitations and joining | FR-009, FR-010 | M | Required for collaborative expense splitting. |
| F-008 | View group members | FR-019 | M | Required to identify available expense participants. |
| F-009 | Rename group | FR-008 | S | Useful but not essential to expense splitting. |
| F-010 | Promote and demote Group Leaders | FR-011 | W | Unnecessary for the initial single-leader group model. |
| F-011 | Member removal and voluntary departure | FR-012–FR-014 | W | Requires established settlement and departure eligibility rules. |
| F-012 | Group deletion and archival | FR-015, FR-017 | W | Requires additional historical record and financial lifecycle management. |
| F-013 | Automatic leadership reassignment | FR-016 | W | Unnecessary while group departure is not supported. |
| F-014 | Former member rejoining | FR-018 | W | Depends on member departure functionality. |

### 2.4 Expense Management

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-015 | Expense creation and recording | FR-020, FR-021 | M | Core application functionality. |
| F-016 | Custom expense participant selection | FR-022 | M | Not all group members participate in every expense. |
| F-017 | Single payer support | FR-023 | M | Supports common shared expense scenarios. |
| F-018 | Multiple payer support | FR-023 | S | Useful but introduces additional financial allocation requirements. |
| F-019 | Expense preview before submission | FR-024, FR-045, FR-046 | M | Allows users to verify financial calculations before recording an expense. |
| F-020 | Mandatory approval from affected members | FR-025–FR-027 | W | Introduces complex approval states and dependencies. |
| F-021 | Basic expense correction | FR-028–FR-032 | M | Users must have a controlled way to correct recording mistakes. A simplified workflow will be used. |
| F-022 | Expense modification and deletion approval workflow | FR-028–FR-034 | W | Requires approval tracking and conflict management. |
| F-023 | Expense flagging and dispute management | FR-035–FR-037 | W | Requires additional dispute and settlement rules. |
| F-024 | View group expenses and expense details | FR-038 | M | Required for transparency and financial verification. |

### 2.5 Expense Splitting and Financial Calculations

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-025 | Equal expense splitting | FR-039 | M | Fundamental expense splitting functionality. |
| F-026 | Itemised expense splitting | FR-040, FR-041 | M | Addresses the original problem of participants ordering differently priced items. |
| F-027 | Manual expense splitting | FR-042 | M | Provides flexibility for situations not covered by other splitting methods. |
| F-028 | GST and service charge allocation | FR-043, FR-044 | M | Addresses a key problem identified during project definition. |
| F-029 | Validation of expense shares and payer amounts | FR-045, FR-046 | M | Essential for financial correctness. |
| F-030 | SGD and JPY expense support | FR-047, FR-048 | M | Supports the currencies identified in the project definition. |
| F-031 | Fixed exchange rate configuration | FR-049 | S | Useful for comparing expenses across currencies. |
| F-032 | Dual currency display | FR-050 | S | Improves convenience when reviewing financial obligations. |
| F-033 | Currency-specific rounding | FR-051 | M | Prevents invalid monetary precision and calculation discrepancies. |
| F-034 | Fair allocation of rounding remainders | FR-052 | M | Ensures equal splits remain as fair as possible. |
| F-035 | Persistent rounding allocations | FR-053 | M | Prevents recorded expense shares from changing unexpectedly. |

### 2.6 Repayment and Debt Simplification

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-036 | Calculate individual expense obligations | FR-054 | M | Required to determine who owes money and who is owed money. |
| F-037 | Aggregate group expense balances | FR-054 | M | Allows users to understand their financial positions across multiple expenses. |
| F-038 | Debt simplification | FR-055, FR-056 | S | Reduces unnecessary transfers but is not required for the core expense calculator. |
| F-039 | Individual expense settlement and repayment recording | FR-057, FR-059–FR-063 | S | Useful for tracking actual repayments once expense splitting is operational. |
| F-040 | Partial repayments | FR-060 | C | Extends the basic repayment workflow. |
| F-041 | Group-level settlement | FR-058, FR-068 | W | Requires an established repayment allocation mechanism. |
| F-042 | Projected outstanding balances | FR-064 | W | Adds complexity to repayment status tracking. |
| F-043 | Repayment correction and cancellation workflow | FR-065, FR-066 | W | Requires financial recalculation and approval mechanisms. |
| F-044 | Duplicate external transfer detection | FR-067 | W | Cannot be reliably guaranteed without external transaction verification. |
| F-045 | Expense settlement status tracking | FR-070 | S | Valuable if repayment recording is implemented. |
| F-046 | Modification of partially settled expenses | FR-071 | W | Introduces complex financial recalculation requirements. |

### 2.7 Refund Management

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-047 | Overpayment detection and refund obligations | FR-073–FR-076 | W | Depends on repayment management. |
| F-048 | Refund recording and confirmation | FR-077, FR-078 | W | Not required for the initial expense splitting prototype. |

### 2.8 Historical Records

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-049 | Expense history | FR-079, FR-084 | M | Users must be able to review previous expenses. |
| F-050 | Retention of voided expense records | FR-080 | M | Prevents expense corrections from silently removing financial history. |
| F-051 | Repayment history | FR-081 | S | Required if repayment recording is implemented. |
| F-052 | Refund history | FR-082 | W | Depends on refund management. |
| F-053 | Basic expense correction history | FR-083 | M | Provides transparency when recorded expenses are corrected. |
| F-054 | Advanced financial audit history | FR-083 | C | Detailed approval and modification history can be introduced later. |
| F-055 | Former member historical access | FR-085–FR-087 | W | Depends on group departure and account lifecycle functionality. |

### 2.9 Access Control and Permissions

| ID | Feature | Related Requirements | Priority | Justification |
| --- | --- | --- | --- | --- |
| F-056 | Authentication of protected operations | FR-088 | M | Essential security requirement. |
| F-057 | Group-based authorisation | FR-089, FR-090 | M | Prevents unauthorised access to group financial records. |
| F-058 | Expense-specific authorisation | FR-089 | M | Prevents unauthorised expense modifications. |
| F-059 | Former member access restrictions | FR-091–FR-093 | W | Relevant to future membership lifecycle functionality. |
| F-060 | Enforcement of financial integrity restrictions | FR-094 | M | Administrative privileges must not bypass financial validation. |
| F-061 | Persistent user identities | FR-095 | M | Financial records must be associated with stable user identities. |

## 3. Non-Functional Requirements for MVP

The first iteration shall prioritise correctness, security, usability and maintainability over large-scale optimisation.

| Category | MVP Requirement | Related Requirements |
| --- | --- | --- |
| Financial accuracy | Expense shares and payer contributions must each equal the total expense amount. | NFR-024, NFR-025 |
| Data integrity | Financial calculations and recorded balances must remain consistent. | NFR-026, NFR-028, NFR-030 |
| Authentication | Protected application functionality must require authentication. | NFR-010, NFR-011, NFR-016 |
| Authorisation | Access restrictions must be enforced by the backend. | NFR-013, NFR-014 |
| Input validation | Invalid and malicious inputs must be rejected. | NFR-015 |
| Privacy | Financial information must only be accessible to authorised users. | NFR-017, NFR-018 |
| Communication security | HTTPS must be used when the application is remotely deployed. | NFR-012 |
| Reliability | Recorded expenses must persist after an application restart. | NFR-019 |
| Atomicity | Financial operations involving multiple records must either succeed completely or leave the records unchanged. | NFR-020 |
| Duplicate submission prevention | Repeated submissions must not unintentionally create duplicate financial records. | NFR-021 |
| Concurrency | Concurrent financial operations must not create inconsistent records. | NFR-031 |
| Usability | Expense creation and splitting must be understandable without extensive external instructions. | NFR-005–NFR-009 |
| Compatibility | The interface must be usable on mobile phones and desktop computers. | NFR-035 |
| Maintainability | UI, business logic and data access responsibilities should be separated. | NFR-037, NFR-038 |
| Testing | Automated tests must cover critical financial calculations and access-control rules. | NFR-039 |
| Documentation | Setup instructions and major financial business rules must be documented. | NFR-040 |

Existing performance and scalability targets shall be treated as preliminary targets.

Extensive load testing, cross-browser compatibility testing and automated backup scheduling may be deferred beyond the first iteration. Recoverable backups must be established before the application is relied upon for actual financial tracking.

## 4. Feature Dependencies

| Feature | Dependencies | Reason |
| --- | --- | --- |
| Group creation | User authentication | Groups must have identifiable owners. |
| Group membership | User registration, group creation | Participants must be associated with existing accounts and groups. |
| Expense creation | Group membership | Expenses belong to specific groups. |
| Equal splitting | Expense total, participant selection | Required to calculate individual expense shares. |
| Itemised splitting | Expense items, prices, participant selection | Required to determine individual consumption amounts. |
| Manual splitting | Participant selection, expense total | Required to validate manually assigned shares. |
| GST and service charge allocation | Expense participants, charge amounts | Charges must be distributed among the correct participants. |
| Expense recording | Financial validation, currency rounding | Invalid financial allocations must not be recorded. |
| Expense obligations | Recorded expense shares and payer contributions | Required to calculate financial responsibilities. |
| Group balances | Recorded expense obligations | Required to aggregate financial positions. |
| Currency conversion | Currency support, fixed exchange rate | Required to display converted financial amounts. |
| Debt simplification | Group balances | Requires consistent net financial positions. |
| Repayment recording | Expense obligations, repayment rules | Required to determine valid repayment amounts. |
| Refund management | Repayment recording | Refunds originate from excess repayments. |
| Group departure | Settlement and outstanding obligation tracking | Required to determine departure eligibility. |

## 5. First Iteration Scope

### 5.1 In Scope

The first working prototype shall include:

- User registration, authentication and logout.
- Persistent expense groups.
- Group Leader and Regular Member roles.
- Group invitations and membership.
- Expense creation with selected participants.
- Single payer support.
- Equal expense splitting.
- Itemised expense splitting.
- Manual expense splitting.
- GST and service charge distribution.
- SGD and JPY expense recording.
- Currency-specific rounding and persistent remainder allocation.
- Expense preview and financial validation.
- Controlled expense correction.
- Individual expense obligation calculations.
- Accumulated group expense balances.
- Expense history.
- Essential authentication, authorisation and financial integrity controls.
- A responsive web interface.
- Persistent database storage.

### 5.2 Optional Scope

The following features may be implemented after all Must Have features are completed:

- Multiple payer support.
- Group renaming.
- Account information management.
- Fixed exchange rate configuration.
- Dual currency display.
- Debt simplification.
- Basic individual expense repayment recording and confirmation.
- Expense settlement status tracking.
- Repayment history.
- Partial repayments.
- Additional financial audit functionality.

Optional financial workflows must have their relevant business rules resolved and tested before being made available.

### 5.3 Out of Scope

The following features are excluded from the first iteration:

- Guest accounts.
- Account deactivation and self-service account deletion workflows.
- Advanced group role management.
- Member removal and group departure workflows.
- Group deletion and archival.
- Mandatory expense approval workflows.
- Expense modification and deletion approval workflows.
- Financial approval reminders.
- Formal expense dispute management.
- Group-level repayment allocation.
- Repayment correction and cancellation workflows.
- Modification of partially settled expenses.
- Refund management.
- Former member historical access.
- Automatic receipt scanning.
- Actual monetary transfers and payment processing.
- External banking integrations.
- Dynamic exchange rates.
- Additional currencies.
- Offline operation and synchronisation.

These exclusions apply to the first iteration only and do not remove the corresponding features from the long-term product specification.

## 6. MVP-Specific Business Rule Changes

Certain existing business rules shall be simplified for the first iteration to reduce implementation complexity while preserving essential financial correctness.

| Related Requirement / Business Rule | First Iteration Behaviour | Justification |
| --- | --- | --- |
| BR-012–BR-015 | Each group initially contains one Group Leader. Role reassignment is deferred. | Simplifies group administration. |
| BR-028 | Each expense initially supports one payer. | Simplifies initial obligation calculations. |
| BR-034 | The expense creator configures participant shares before recording the expense. | Avoids collaborative draft editing complexity. |
| BR-035–BR-039 | The expense creator previews and records an expense without requiring approval from other participants. | Avoids implementing a full approval workflow. |
| BR-052–BR-064 | Recorded expenses cannot be directly overwritten. The expense creator may void an expense that has no repayments and create a corrected replacement. Original records are preserved. | Allows corrections while maintaining transparency. |
| BR-065–BR-070 | Formal dispute management is deferred. Members communicate externally regarding incorrect expenses. | Reduces workflow complexity. |
| BR-045–BR-047 | SGD and JPY balances are maintained separately. Cross-currency settlement is not supported in the first iteration. | Avoids conversion-related settlement discrepancies. |
| BR-085 | Group-level settlement is deferred. | Avoids complex repayment allocation requirements. |
| BR-095–BR-101 | Refund management is deferred. If optional repayments are implemented, repayment records exceeding outstanding obligations are rejected. | Prevents unsupported refund obligations. |

### 6.1 Expense Correction Behaviour

The first iteration shall distinguish between draft, recorded and voided expenses.

- Draft expenses may be modified by their creators before recording.
- Recording an expense requires successful financial validation.
- Recorded expenses contribute to group expense balances.
- Recorded expenses cannot be directly overwritten.
- An expense creator may void their own recorded expense, provided that no repayments have been associated with it.
- Voided expenses no longer contribute to active expense balances but remain available in the expense history.
- A corrected expense may be created as a replacement.

Group members are assumed to communicate with one another when inaccuracies are identified.

This simplified approach does not provide the mutual approval guarantees defined in the complete product specification.

### 6.2 Expense Balance Behaviour

The application shall calculate financial positions using recorded, non-voided expenses.

Until repayment functionality is implemented, these balances represent financial obligations generated by recorded expenses rather than verified remaining debts after external repayments.

The application shall not automatically assume that external monetary transfers have occurred.

### 6.3 Proposed Calculation Policies

The following policies are proposed for the first iteration, subject to review and approval:

- Financial amounts shall be represented using the supported precision of their currency.
- Expense totals must be greater than zero.
- Individual expense shares cannot be negative.
- Every expense must contain at least one payer and one participant with a positive financial amount.
- Users shall enter actual GST and service charge amounts from their receipts.
- GST and service charges shall be distributed equally among selected participants.
- Shared items may be divided equally among their selected consumers.
- Manually entered final expense shares must collectively equal the expense total.
- Rounding allocations shall remain unchanged when an unchanged expense is reopened.
- Financial obligations from different currencies shall not be combined.

## 7. Outstanding Decisions Relevant to MVP

The detailed outstanding decision register remains in Section 7 of `03-requirements-analysis.md`.

Only decisions affecting the first iteration need to be resolved before implementing their respective functionality.

| Decision ID | Issue | Required Resolution Stage |
| --- | --- | --- |
| OD-01 | Expense share redistribution | Before implementing participant selection and splitting. |
| OD-11 | Concurrent financial operations | Before implementing expense recording and correction. |
| OD-13 | Currency and exchange rate behaviour | Before implementing currency-related functionality. |
| OD-14 | Shared items in itemised splitting | Before implementing itemised splitting. |
| OD-21 | GST and service charge calculation | Before implementing additional charge allocation. |
| OD-22 | Validation of financial amounts | Before implementing expense creation and validation. |
| OD-15 | Debt simplification objective | Before implementing optional debt simplification. |
| OD-23 | Debt simplification recalculation triggers | Before implementing optional debt simplification. |

Proposed resolutions are documented in Section 6.3 but remain subject to project owner approval.

Other outstanding decisions shall be revisited when their corresponding features enter the implementation scope.

## 8. MVP Completion Criteria

The first iteration shall be considered complete when the following conditions are satisfied:

### Core Functionality

- [ ] Users can register, log in and log out.
- [ ] Users can create groups and invite other registered users.
- [ ] Users can create expenses and select their participants.
- [ ] Users can perform equal, itemised and manual expense splitting.
- [ ] Users can include GST and service charges.
- [ ] Users can record expenses in SGD and JPY.
- [ ] Users can preview calculated expense shares before recording.
- [ ] Users can view individual expense obligations and group expense balances.
- [ ] Users can review previous expenses and their correction history.
- [ ] Users can correct incorrectly recorded expenses through the established correction workflow.

### Financial Correctness

- [ ] Combined individual expense shares equal their respective expense totals.
- [ ] Payer contributions equal their respective expense totals.
- [ ] Rounding does not create or remove monetary value.
- [ ] Rounding allocations remain persistent.
- [ ] Invalid financial inputs are rejected.
- [ ] Financial obligations remain consistent following expense recording and voiding.
- [ ] SGD and JPY balances remain separated.

### Security and Reliability

- [ ] Unauthenticated users cannot access protected functionality.
- [ ] Users cannot access groups to which they do not belong.
- [ ] Unauthorised users cannot modify expenses.
- [ ] Repeated submissions do not unintentionally duplicate financial records.
- [ ] Financial records persist after application restarts.
- [ ] Critical financial calculations and access-control tests pass.
- [ ] No known critical financial integrity or security defects remain.

### Usability and Delivery

- [ ] Core functionality is accessible through a web interface.
- [ ] The interface is usable on mobile and desktop devices.
- [ ] Representative users can complete a shared expense journey.
- [ ] Application setup and execution instructions are documented.
- [ ] The working prototype can be accessed in a controlled testing environment.

Completion of optional features is not required for the first iteration to be considered successful.

## 9. Proposed Development Iterations

| Iteration | Primary Objective | Status |
| --- | --- | --- |
| Iteration 1 | Working expense splitting prototype | Target: 31 January 2027 |
| Iteration 2 | Repayment management, debt simplification and financial settlement | Not scheduled |
| Iteration 3 | Financial approval workflows, dispute management and refunds | Not scheduled |
| Iteration 4 | Advanced account lifecycle, group membership lifecycle and historical access | Not scheduled |
| Future iterations | Receipt scanning, payment integrations and additional enhancements | Not scheduled |

The scope and ordering of subsequent iterations may be revised based on implementation experience, user feedback and available development resources.