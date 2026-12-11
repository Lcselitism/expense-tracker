# Requirements Analysis

# 1. Functional Requirements

**Source references:**
- S1-QX: Stage 1 — Project Definition, Question X.
- S2-QX: Stage 2 — Users and Stakeholders, Question X.
- US-XX: User story defined in Stage 2.

## 1.1 Account Management

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-001 | The system shall allow users to register an account. | S2-Q2 |
| FR-002 | The system shall allow registered users to authenticate and access their accounts. | S2-Q2 |
| FR-003 | The system shall allow registered users to manage their account information, including their email address. | S2-Q5 |
| FR-004 | The system shall allow registered users to deactivate their accounts while preserving existing financial records and obligations. | S2-Q5 |
| FR-005 | The system shall allow eligible users to delete their accounts, provided that they have no outstanding financial obligations or pending financial approval requests. | S2-Q5 |

## 1.2 Group Management

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-006 | The system shall allow registered users to create multiple independent expense groups. | US-01, S1-Q12 |
| FR-007 | The system shall automatically assign the Group Leader role to the creator of a group. | S2-Q3 |
| FR-008 | The system shall allow Group Leaders to rename their groups. | S2-Q3 |
| FR-009 | The system shall allow Group Leaders to invite registered users to join their groups. | US-02 |
| FR-010 | The system shall allow invited users to join a group as Regular Members. | S2-Q3 |
| FR-011 | The system shall allow Group Leaders to promote Regular Members to Group Leaders and demote other Group Leaders, subject to leadership requirements. | US-02, S2-Q3 |
| FR-012 | The system shall allow Group Leaders to remove eligible group members. | US-02 |
| FR-013 | The system shall allow eligible group members to voluntarily leave a group. | US-12 |
| FR-014 | The system shall prevent members from leaving or being removed from a group while they have outstanding financial obligations, outstanding refunds or pending financial approval requests. | S2-Q5 |
| FR-015 | The system shall allow Group Leaders to delete groups that have no outstanding financial obligations. | S2-Q3 |
| FR-016 | The system shall automatically reassign leadership to a randomly selected remaining member if the last Group Leader leaves without appointing a successor. | S2-Q3 |
| FR-017 | The system shall automatically archive a group when its last remaining member leaves. | S2-Q3 |
| FR-018 | The system shall allow former group members to rejoin a group through an invitation from a Group Leader. | S2-Q5 |
| FR-019 | The system shall allow current group members to view the group's membership list. | S2-Q8.1 |

## 1.3 Expense Management

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-020 | The system shall allow current group members to create expenses within groups in which they belong and are involved in the expense. | US-03, S2-Q4 |
| FR-021 | The system shall allow expense creators to specify expense details, including the expense name, total amount and currency. | US-03, S1-Q16 |
| FR-022 | The system shall allow expense creators to select the participants involved in an expense. | US-03 |
| FR-023 | The system shall allow expense creators to specify one or multiple payers and their respective payment amounts. | US-03, S2-Q4 |
| FR-024 | The system shall allow expense participants to customise their individual expense shares or exclude themselves before expense confirmation. | US-04 |
| FR-025 | The system shall allow expense payers and participants to review, approve or reject their respective payment amounts and expense shares. | US-05 |
| FR-026 | The system shall confirm an expense and update outstanding financial balances only after all financially affected members have approved it. | US-05, S2-Q3 |
| FR-027 | The system shall allow expense creators to revise and resubmit rejected expenses for approval or cancel them. | S2-Q3 |
| FR-028 | The system shall allow Group Leaders and expense creators to initiate expense modification requests. | US-06, S2-Q3 |
| FR-029 | The system shall allow Group Leaders and expense creators to initiate expense deletion requests. | S2-Q3 |
| FR-030 | The system shall allow expense participants and payers to request corrections to their respective expense shares and payment amounts. | S2-Q3, S2-Q4 |
| FR-031 | The system shall allow financially affected members to approve or reject expense modification and deletion requests. | S2-Q3 |
| FR-032 | The system shall apply financial modifications and deletions only after all financially affected members have approved the request. | S2-Q3 |
| FR-033 | The system shall allow request initiators to cancel their pending expense modification or deletion requests. | S2-Q3 |
| FR-034 | The system shall send reminders to affected members who have not responded to pending expense modification or deletion requests. | S2-Q3 |
| FR-035 | The system shall allow current group members to flag expenses they believe contain incorrect information or calculations. | US-06 |
| FR-036 | The system shall allow relevant expense payers to respond to flagged expenses. | S2-Q4 |
| FR-037 | The system shall prevent settlement of disputed expenses until the disputes have been resolved. | S2-Q4 |
| FR-038 | The system shall allow current group members to view all expenses recorded within their group, regardless of their participation in individual expenses. | S2-Q4 |

## 1.4 Expense Splitting and Calculations

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-039 | The system shall allow users to split an expense equally among its selected participants. | S1-Q11, S1-Q16 |
| FR-040 | The system shall allow users to record individual items and their respective prices and assign them to expense participants. | S1-Q11, S1-Q16 |
| FR-041 | The system shall calculate individual expense shares based on the items assigned to each participant when itemised splitting is selected. | S1-Q16 |
| FR-042 | The system shall allow users to manually specify individual expense shares. | US-04, S2-Q4 |
| FR-043 | The system shall allow users to include GST and service charges in an expense. | S1-Q10 |
| FR-044 | The system shall distribute GST and service charges equally among the expense participants, regardless of their individual order amounts. | S1-Q10 |
| FR-045 | The system shall validate that the combined individual expense shares equal the total expense amount. | S1-Q15, S2-Q4 |
| FR-046 | The system shall validate that the combined payment amounts of all expense payers equal the total expense amount. | S2-Q4 |
| FR-047 | The system shall support expense recording and financial tracking in Singapore Dollars (SGD) and Japanese Yen (JPY). | S1-Q8, S1-Q14 |
| FR-048 | The system shall maintain outstanding financial balances separately for SGD and JPY. | S1-Q14 |
| FR-049 | The system shall support currency conversion between SGD and JPY using a fixed exchange rate established on the departure date. | S1-Q14 |
| FR-050 | The system shall display amounts owed and amounts receivable in both SGD and JPY using the established exchange rate. | S1-Q16 |
| FR-051 | The system shall round individual expense shares according to the supported precision of the expense currency. | S1-Q15 |
| FR-052 | The system shall distribute indivisible rounding remainders among randomly selected participants while keeping individual shares as equal as possible and ensuring their sum equals the total expense amount. | S1-Q15, S1-Q16 |
| FR-053 | The system shall preserve rounding remainder allocations for each expense so that refreshing or reopening the expense does not change the assigned amounts. | S1-Q15 |

## 1.5 Repayment and Debt Simplification

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-054 | The system shall calculate and track the outstanding financial obligations of each group member. | US-07 |
| FR-055 | The system shall simplify outstanding group debts to reduce unnecessary monetary transfers while preserving each member's net financial position. | US-07, S1-Q11 |
| FR-056 | The system shall display both original financial obligations and simplified outstanding debts. | US-07 |
| FR-057 | The system shall allow members to settle individual expenses independently. | S1-Q13, S2-Q6 |
| FR-058 | The system shall allow members to settle accumulated group-level financial obligations through simplified repayments. | S1-Q13, S2-Q6 |
| FR-059 | The system shall allow repayment senders and recipients to initiate repayment records for monetary transfers made outside the application. | US-08, S2-Q6 |
| FR-060 | The system shall allow members to record partial and full repayments. | US-08 |
| FR-061 | The system shall allow repayment senders and recipients to review, confirm or reject repayment records. | US-09, S2-Q6 |
| FR-062 | The system shall track repayment statuses as pending, confirmed, rejected or cancelled. | S2-Q6 |
| FR-063 | The system shall update actual outstanding financial balances only after both the repayment sender and recipient have confirmed the repayment. | US-09 |
| FR-064 | The system shall display pending repayment amounts and projected outstanding balances separately from actual outstanding balances, if projected balances are provided. | S2-Q6 |
| FR-065 | The system shall allow repayment senders and recipients to request corrections or cancellations of confirmed repayments. | S2-Q6 |
| FR-066 | The system shall apply corrections or cancellations of confirmed repayments only after both parties have approved the request. | S2-Q6 |
| FR-067 | The system shall prevent the same real-world monetary transfer from being recorded as multiple repayments. | S2-Q6 |
| FR-068 | The system shall allocate confirmed group-level repayments against their underlying financial obligations. | S2-Q6 |
| FR-069 | The system shall recalculate simplified outstanding debts following confirmed repayments and repayment corrections or cancellations. | S2-Q6 |
| FR-070 | The system shall classify expenses as unsettled, partially settled or fully settled based on their remaining financial obligations. | S2-Q6 |
| FR-071 | The system shall account for previously confirmed repayments when recalculating financial obligations following an approved modification or deletion of a partially settled expense. | S2-Q3, S2-Q4 |
| FR-072 | The system shall prevent users from modifying or deleting fully settled expenses. | S2-Q3, S2-Q4 |

## 1.6 Refund Management

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-073 | The system shall identify overpayments when a confirmed repayment exceeds the relevant outstanding financial obligation. | US-10, S2-Q6 |
| FR-074 | The system shall record excess repayment amounts as separate outstanding refund obligations. | US-10 |
| FR-075 | The system shall display outstanding refunds separately from ordinary outstanding debts. | US-10 |
| FR-076 | The system shall exclude outstanding refunds from ordinary debt simplification calculations. | S2-Q6 |
| FR-077 | The system shall allow refund senders and recipients to record and confirm refund repayments. | S2-Q6 |
| FR-078 | The system shall update outstanding refund balances only after both the refund sender and recipient have confirmed the refund repayment. | S2-Q6 |

## 1.7 Historical Records

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-079 | The system shall maintain historical records of unsettled, partially settled and fully settled expenses. | US-11, S1-Q13 |
| FR-080 | The system shall retain deleted expense records for historical tracking and accountability. | S2-Q3 |
| FR-081 | The system shall retain historical records of confirmed, rejected and cancelled repayments. | S2-Q6 |
| FR-082 | The system shall retain historical refund records. | S2-Q6 |
| FR-083 | The system shall maintain modification histories for expenses and repayments. | US-11 |
| FR-084 | The system shall allow current group members to access their group's historical financial records, including records created before they joined. | S2-Q4 |
| FR-085 | The system shall allow former group members to access historical financial records as they existed up to their departure date in read-only mode. | US-11, S2-Q5 |
| FR-086 | The system shall restore access to the group's historical financial records when a former member rejoins the group. | S2-Q5 |
| FR-087 | The system shall preserve historical financial records following member departure, removal, account deactivation or account deletion. | S2-Q5 |

## 1.8 Access Control and Permissions

| ID | Requirement | Source |
| ------ | ----------- | ------ |
| FR-088 | The system shall restrict application functionality to registered users. | S2-Q2 |
| FR-089 | The system shall enforce permissions according to group roles, expense-specific roles and repayment-specific roles. | S2-Q8 |
| FR-090 | The system shall prevent unauthorised users from accessing group information and financial records. | S2-Q4 |
| FR-091 | The system shall prevent late-joining members from modifying expenses recorded before they joined the group. | S2-Q4 |
| FR-092 | The system shall prevent former group members from accessing new financial records created after their departure unless they rejoin the group. | S2-Q5 |
| FR-093 | The system shall prevent former group members from incurring additional financial obligations while they are outside the group. | S2-Q5 |
| FR-094 | The system shall prevent Group Leaders from overriding financial approval requirements and financial integrity restrictions. | S2-Q3, S2-Q8 |
| FR-095 | The system shall associate financial records with persistent user identities so that changes to account email addresses do not affect existing financial obligations. | S2-Q5 |

## 1.9 Functional Requirements Summary

| Category | Requirements | Total |
| -------- | ------------ | ----- |
| Account Management | FR-001 to FR-005 | 5 |
| Group Management | FR-006 to FR-019 | 14 |
| Expense Management | FR-020 to FR-038 | 19 |
| Expense Splitting and Calculations | FR-039 to FR-053 | 15 |
| Repayment and Debt Simplification | FR-054 to FR-072 | 19 |
| Refund Management | FR-073 to FR-078 | 6 |
| Historical Records | FR-079 to FR-087 | 9 |
| Access Control and Permissions | FR-088 to FR-095 | 8 |
| **Total** | | **95** |

These functional requirements define what the system must support without prescribing how the functionality will be implemented.

Outstanding decisions carried forward from Stage 2, including expense share redistribution, approval invalidation, repayment allocation and duplicate repayment detection, remain unresolved and will be addressed under Section 7 — Outstanding Decisions.



## 2. Non-Functional Requirements

| ID | Category | Requirement | Verification Method |
| ------ | -------- | ----------- | ------------------- |
| NFR-001 | Performance | The system shall complete equal, itemised and manual expense-splitting calculations within 1 second for expenses involving up to 20 participants. | Performance testing using expenses with varying numbers of participants and items. |
| NFR-002 | Performance | The system shall calculate and display simplified group debts within 2 seconds for a group containing up to 20 members and 1,000 expense records. | Performance testing using generated group expense records. |
| NFR-003 | Performance | The system shall load commonly accessed pages, including the group dashboard, expense details and outstanding balances, within 3 seconds under normal network conditions. | Page-loading performance testing using representative devices and network conditions. |
| NFR-004 | Performance | The system shall process expense creation, approval, modification and repayment confirmation requests within 2 seconds under normal operating conditions. | Response-time testing of financial operations. |
| NFR-005 | Usability | The system shall provide an interface that allows users to create expenses, select participants, split expenses and record repayments without requiring external instructions. | Usability testing with at least five representative users, with at least four completing the specified tasks without assistance. |
| NFR-006 | Usability | The system shall clearly distinguish between pending, confirmed, rejected, disputed, partially settled and fully settled records wherever the respective statuses are applicable. | User interface inspection and usability testing. |
| NFR-007 | Usability | The system shall provide clear feedback when an operation fails, including the reason for rejection and any actions required from the user. | Functional testing of invalid inputs, unauthorised actions and rejected financial operations. |
| NFR-008 | Usability | The system shall clearly distinguish between amounts owed, amounts receivable, pending repayments and outstanding refunds. | User interface inspection and usability testing. |
| NFR-009 | Usability | The system shall clearly identify the currency associated with every displayed financial amount. | User interface inspection using SGD and JPY financial records. |
| NFR-010 | Security | The system shall require authentication before users can access protected application functionality and financial records. | Authentication and unauthenticated-access testing. |
| NFR-011 | Security | The system shall protect user credentials and shall not store passwords in plaintext if password-based authentication is used. | Authentication implementation and credential-storage inspection. |
| NFR-012 | Security | The system shall encrypt data transmitted between the client and server using HTTPS. | Network and deployment configuration inspection. |
| NFR-013 | Security | The system shall enforce authorisation on the server for all protected group, expense, repayment and account operations. | Authorisation testing using accounts with different roles and permissions, including direct API requests. |
| NFR-014 | Security | The system shall prevent users from accessing or modifying financial records for which they do not possess the required permissions. | Access-control testing using unauthorised users, former members and members with insufficient privileges. |
| NFR-015 | Security | The system shall validate user-provided inputs to prevent malicious or invalid data from compromising the application or its financial records. | Input-validation and security testing using malformed and malicious inputs. |
| NFR-016 | Security | The system shall protect authenticated sessions against unauthorised reuse and invalidate the relevant session when a user logs out. | Session-management testing. |
| NFR-017 | Privacy | The system shall limit access to personal and financial information according to the established group membership and historical access rules. | Privacy and access-control testing. |
| NFR-018 | Privacy | The system shall retain only personal information necessary for its supported functionality and applicable privacy requirements. | Review of stored personal information and data-retention practices. |
| NFR-019 | Reliability | The system shall persist successfully completed financial operations so that confirmed expenses, repayments and refunds remain available after an application restart. | Application restart and data-persistence testing. |
| NFR-020 | Reliability | The system shall ensure that financial operations affecting multiple records are completed entirely or leave all affected financial records unchanged if an operation fails. | Failure-injection and transaction-integrity testing. |
| NFR-021 | Reliability | The system shall prevent repeated submission of the same financial operation from unintentionally creating duplicate records or applying the same balance adjustment multiple times. | Repeated-request and concurrent-submission testing. |
| NFR-022 | Reliability | The system shall maintain regular backups of stored application data at least once every 24 hours. | Backup configuration inspection and backup execution testing. |
| NFR-023 | Reliability | The system shall support restoration of application data from the latest successful backup. | Backup restoration and recovery testing. |
| NFR-024 | Data Integrity | The system shall ensure that the combined expense shares of all participants equal the total expense amount for every confirmed expense. | Unit testing and financial invariant testing. |
| NFR-025 | Data Integrity | The system shall ensure that the combined payment amounts of all payers equal the total expense amount for every confirmed expense. | Unit testing and financial invariant testing. |
| NFR-026 | Data Integrity | The system shall maintain consistent financial balances following expense confirmation, modification, deletion, repayment, repayment correction, cancellation and refund settlement. | Integration testing across financial operation lifecycles. |
| NFR-027 | Data Integrity | The system shall preserve each member's net financial position when simplifying ordinary group debts within the same currency. | Debt simplification and financial invariant testing. |
| NFR-028 | Data Integrity | The system shall ensure that, within each group and currency, the combined signed net financial positions of all affected parties equal zero when all recorded obligations, including refunds, are accounted for. | Financial invariant testing using multiple expenses, repayments and refunds. |
| NFR-029 | Data Integrity | The system shall prevent pending, rejected or unapproved financial changes from affecting confirmed outstanding balances. | Financial approval workflow testing. |
| NFR-030 | Data Integrity | The system shall represent financial amounts with sufficient precision to avoid unintended rounding errors and discrepancies in outstanding balances. | Numerical accuracy testing using decimal amounts, indivisible expenses and currency conversions. |
| NFR-031 | Data Integrity | The system shall maintain consistent financial records when multiple users perform concurrent operations involving the same expense or repayment. | Concurrency testing using simultaneous approvals, modifications and repayments. |
| NFR-032 | Data Integrity | The system shall ensure that every active group contains at least one Group Leader. | Group lifecycle and role-management testing. |
| NFR-033 | Auditability | The system shall maintain sufficient historical information to identify the nature, initiator, timing and outcome of financial modifications and approval decisions. | Historical record and audit trail inspection. |
| NFR-034 | Auditability | The system shall prevent ordinary users from directly altering or removing historical financial records outside the established approval mechanisms. | Access-control and historical record integrity testing. |
| NFR-035 | Compatibility | The system shall provide a responsive web interface suitable for mobile phones, tablets and desktop computers. | Responsive layout testing across representative screen sizes. |
| NFR-036 | Compatibility | The system shall support the current stable versions of commonly used web browsers, including Google Chrome, Safari, Microsoft Edge and Mozilla Firefox, at the time of release. | Cross-browser compatibility testing. |
| NFR-037 | Maintainability | The system shall separate user interface functionality, business logic and data-access responsibilities sufficiently to allow individual components to be maintained independently. | Architecture and source-code review. |
| NFR-038 | Maintainability | The system shall organise expense-splitting methods so that additional splitting methods can be introduced without rewriting unrelated account, group or repayment functionality. | Architecture review and extension testing. |
| NFR-039 | Maintainability | The system shall provide automated tests for critical financial calculations, approval workflows and access-control rules. | Automated test-suite inspection and execution. |
| NFR-040 | Maintainability | The system shall provide documentation covering application setup, configuration, financial calculation logic and major business rules. | Documentation review and application setup testing. |
| NFR-041 | Scalability | The system shall support an initial target of at least 100 registered users, 50 active groups and up to 20 members per group. | Load testing using representative user and group data. |
| NFR-042 | Scalability | The system shall support at least 1,000 expense records per group without exceeding the established performance requirements. | Performance and data-volume testing. |
| NFR-043 | Scalability | The system shall support at least 20 concurrent active users without compromising financial correctness or exceeding the established response-time requirements under normal network conditions. | Concurrent-user load testing. |

### 2.1 Non-Functional Requirements Summary

| Category | Requirements | Total |
| -------- | ------------ | ----- |
| Performance | NFR-001 to NFR-004 | 4 |
| Usability | NFR-005 to NFR-009 | 5 |
| Security | NFR-010 to NFR-016 | 7 |
| Privacy | NFR-017 to NFR-018 | 2 |
| Reliability | NFR-019 to NFR-023 | 5 |
| Data Integrity | NFR-024 to NFR-032 | 9 |
| Auditability | NFR-033 to NFR-034 | 2 |
| Compatibility | NFR-035 to NFR-036 | 2 |
| Maintainability | NFR-037 to NFR-040 | 4 |
| Scalability | NFR-041 to NFR-043 | 3 |
| **Total** | | **43** |

The performance, scalability and backup targets are preliminary targets established for the initial intended user base. They may be revised following implementation and testing.




## 3. Business Rules
These rules define the conditions and restrictions that govern your application's behaviour. Unlike functional requirements, which describe what the system can do, business rules describe what must remain true when those functions are performed.

### 3.1 Account Management

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-001 | All users must register an account before accessing protected application functionality. Guest accounts are not supported. | FR-001, FR-002, FR-088 |
| BR-002 | Financial records and group memberships must be associated with a persistent user identity rather than directly with an email address. | FR-095 |
| BR-003 | Changing a user's email address must not affect existing financial obligations, group memberships or historical records. | FR-003, FR-095 |
| BR-004 | Users cannot delete their accounts while they have outstanding financial obligations or pending financial approval requests. | FR-005 |
| BR-005 | Account deactivation must preserve existing financial records, group memberships and outstanding financial obligations. | FR-004, FR-087 |
| BR-006 | Registering a new account must not eliminate financial obligations associated with an existing account. | FR-095 |
| BR-007 | Account deletion must not invalidate the financial records of other users. Personal information must be retained or removed in accordance with applicable privacy requirements. | FR-005, FR-087 |

### 3.2 Group Management

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-008 | All registered users are permitted to create groups. | FR-006 |
| BR-009 | The creator of a group must automatically become its first Group Leader. | FR-007 |
| BR-010 | Users may only join or rejoin a group through an invitation from an existing Group Leader. | FR-009, FR-010, FR-018 |
| BR-011 | Only Group Leaders may rename groups, manage group membership and modify group roles. | FR-008, FR-009, FR-011, FR-012 |
| BR-012 | A group may contain multiple Group Leaders, all possessing equal administrative authority. | FR-011, FR-089 |
| BR-013 | Every active group must contain at least one Group Leader. | FR-007, FR-011, FR-016 |
| BR-014 | A Group Leader cannot be demoted if the demotion would leave an active group without a Group Leader. | FR-011 |
| BR-015 | If the last Group Leader leaves a group without appointing a successor, leadership must be reassigned randomly to one of the remaining members, provided that at least one member remains. | FR-016 |
| BR-016 | When the last remaining member leaves a group, the group must be archived to preserve its historical financial records. | FR-017 |
| BR-017 | Members cannot leave or be removed from a group while they have unsettled financial obligations, regardless of whether they owe money or are owed money. | FR-012, FR-013, FR-014 |
| BR-018 | A zero net financial balance alone is insufficient to determine whether a member is eligible to leave or be removed from a group. | FR-014 |
| BR-019 | Members may only leave or be removed once their individual financial obligations have been settled or confirmed debt simplification has eliminated their involvement in remaining repayments. | FR-012, FR-013, FR-014 |
| BR-020 | Members involved in pending expense, repayment or refund approval requests cannot leave or be removed until the relevant requests have been resolved. | FR-014 |
| BR-021 | Outstanding refunds must be treated as unsettled financial obligations when determining eligibility for group departure, member removal and group deletion. | FR-014, FR-015, FR-074 |
| BR-022 | A group cannot be deleted while any unsettled financial obligations remain. | FR-015 |
| BR-023 | Group Leaders cannot override financial restrictions governing group departure, member removal or group deletion. | FR-014, FR-015, FR-094 |
| BR-024 | A member's departure or removal must not adversely affect the financial balances or historical records of the remaining group members. | FR-013, FR-087 |

### 3.3 Expense Creation and Participation

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-025 | Only current group members who are involved in an expense may create that expense within the group. | FR-020 |
| BR-026 | Group membership does not automatically imply participation in every expense within the group. | FR-022 |
| BR-027 | Expense creators, expense payers and expense participants are separate roles, and a member may hold multiple roles simultaneously. | FR-020, FR-022, FR-023, FR-089 |
| BR-028 | An expense may have one or multiple payers. | FR-023 |
| BR-029 | An expense payer does not need to be a consumer of the expense and may have an individual expense share of zero. | FR-023, FR-024 |
| BR-030 | Members who did not participate in an expense must not be assigned a positive expense share. | FR-022, FR-024 |
| BR-031 | The combined individual expense shares of all participants must equal the total expense amount. | FR-045 |
| BR-032 | The combined payment amounts of all payers must equal the total expense amount. | FR-046 |
| BR-033 | Individual expense payers cannot unilaterally modify another payer's recorded payment amount. | FR-025, FR-030 |
| BR-034 | Before an expense is confirmed, participants may request changes to their individual expense shares or exclude themselves without requiring approval from a Group Leader. | FR-024 |
| BR-035 | Every financially affected member must approve the expense before it is confirmed. | FR-025, FR-026 |
| BR-036 | Every expense payer must confirm their respective recorded payment amount, and every affected expense participant must confirm their respective expense share. | FR-025, FR-026 |
| BR-037 | Pending and rejected expenses must not affect confirmed outstanding financial balances. | FR-026 |
| BR-038 | If any financially affected member rejects an expense, the expense creator must revise and resubmit it for approval or cancel the expense. | FR-027 |
| BR-039 | Changes to payment amounts, expense shares or participation after expense confirmation must follow the established expense modification approval process. | FR-028, FR-030, FR-031, FR-032 |

### 3.4 Expense Splitting and Financial Calculations

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-040 | Expenses using equal splitting must be divided as evenly as possible among the selected expense participants. | FR-039, FR-052 |
| BR-041 | Expenses using itemised splitting must calculate individual expense shares based on the items and prices assigned to each participant. | FR-040, FR-041 |
| BR-042 | Manually specified expense shares must collectively equal the total expense amount and require approval from all financially affected members. | FR-042, FR-045 |
| BR-043 | GST and service charges must be distributed equally among expense participants rather than proportionally to their individual order amounts. | FR-043, FR-044 |
| BR-044 | Financial calculations must support SGD and JPY during the initial application release. | FR-047 |
| BR-045 | Outstanding financial balances in SGD and JPY must be maintained separately. | FR-048 |
| BR-046 | Currency conversion between SGD and JPY must use the fixed exchange rate established for the trip based on its departure date. | FR-049 |
| BR-047 | Displaying a converted financial amount must not alter the original recorded financial obligation or its currency. | FR-048, FR-050 |
| BR-048 | SGD financial amounts must be represented to a precision of two decimal places, while JPY financial amounts must be represented in whole yen. | FR-051 |
| BR-049 | Rounding must not cause the combined individual expense shares to differ from the total expense amount. | FR-045, FR-051, FR-052 |
| BR-050 | Indivisible rounding remainders must be distributed randomly among eligible participants while keeping equal-split expense shares as close to one another as possible. | FR-052 |
| BR-051 | Rounding remainder allocations must remain associated with their assigned participants when the same expense is refreshed or reopened. | FR-053 |

### 3.5 Expense Modification and Deletion

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-052 | Group Leaders and expense creators may initiate general expense modification or deletion requests, subject to the applicable membership and historical access restrictions. | FR-028, FR-029, FR-091 |
| BR-053 | Expense participants may request corrections to their own expense shares or participation, and expense payers may request corrections to their own payment amounts. | FR-030 |
| BR-054 | Expense modifications and deletions affecting financial obligations require approval from all financially affected members. | FR-031, FR-032 |
| BR-055 | Only one pending modification or deletion request may exist for an expense at any given time. | FR-028, FR-029, FR-032 |
| BR-056 | Only the initiator of a pending expense modification or deletion request may cancel that request. | FR-033 |
| BR-057 | Financially affected members who have not responded to pending expense modification or deletion requests must receive reminders. | FR-034 |
| BR-058 | A lack of response to an approval request must not be treated as approval. | FR-031, FR-032 |
| BR-059 | Pending expense modification and deletion requests must not affect existing confirmed outstanding balances. | FR-032 |
| BR-060 | If any financially affected member rejects an expense modification or deletion request, the original expense must remain unchanged. | FR-031, FR-032 |
| BR-061 | Group Leaders cannot unilaterally modify or delete expenses that affect the financial obligations of other members. | FR-028, FR-029, FR-094 |
| BR-062 | Partially settled expenses may be modified or deleted through the established approval process, provided that all previously confirmed repayments are accounted for. | FR-071 |
| BR-063 | Fully settled expenses must remain read-only and cannot be directly modified or deleted. | FR-072 |
| BR-064 | Approved expense modifications and deletions must preserve relevant historical records for transparency and accountability. | FR-080, FR-083 |

### 3.6 Expense Disputes

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-065 | Any current group member may flag an expense, regardless of their role or financial involvement in the expense. | FR-035 |
| BR-066 | The relevant expense payer or payers are responsible for responding to flagged expenses. | FR-036 |
| BR-067 | Settlement of an entire disputed expense must be prevented until the dispute is resolved. | FR-037 |
| BR-068 | Disputing a previously confirmed expense must not alter its existing financial obligations unless an approved correction is applied. | FR-032, FR-037 |
| BR-069 | An expense dispute must remain unresolved if the relevant members cannot reach an agreement. | FR-035, FR-036, FR-037 |
| BR-070 | Former members and individuals outside the group cannot flag the group's expenses. | FR-035, FR-089, FR-090 |

### 3.7 Repayments and Debt Simplification

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-071 | Expense payers, repayment senders and repayment recipients must be treated as separate financial roles. | FR-059, FR-089 |
| BR-072 | A repayment recipient does not necessarily need to be the original expense payer because of debt simplification. | FR-055, FR-058 |
| BR-073 | Either the repayment sender or repayment recipient may initiate a repayment record. | FR-059 |
| BR-074 | All actual monetary transfers must occur outside the application. | FR-059 |
| BR-075 | Repayments must be classified as pending, confirmed, rejected or cancelled. | FR-062 |
| BR-076 | Both the repayment sender and repayment recipient must confirm a repayment before it affects actual outstanding financial balances. | FR-061, FR-063 |
| BR-077 | Pending, rejected and cancelled repayments must not contribute to the reduction of outstanding financial obligations. | FR-062, FR-063, FR-066 |
| BR-078 | Pending repayment amounts and projected outstanding balances, if displayed, must be clearly distinguished from confirmed outstanding balances. | FR-064 |
| BR-079 | A single real-world monetary transfer must not be recorded as multiple repayments. | FR-067 |
| BR-080 | If a repayment record already exists for a monetary transfer, the other party must respond to that existing record rather than create another repayment record for the same transfer. | FR-061, FR-067 |
| BR-081 | Confirmed repayments may only be corrected or cancelled with approval from both the repayment sender and repayment recipient. | FR-065, FR-066 |
| BR-082 | Until both parties approve a proposed repayment correction or cancellation, the original confirmed repayment must remain valid. | FR-066 |
| BR-083 | Correcting or cancelling a repayment record within the application does not reverse an actual monetary transfer made outside the application. | FR-065, FR-066 |
| BR-084 | Confirmed partial repayments must reduce the corresponding outstanding financial obligation by the confirmed repayment amount, up to the amount owed. | FR-060, FR-063, FR-073 |
| BR-085 | Members may settle financial obligations at either the individual expense level or the overall group level. | FR-057, FR-058 |
| BR-086 | Debt simplification must preserve each affected member's net financial position within the relevant currency. | FR-055 |
| BR-087 | Debt simplification must not mix financial obligations belonging to different groups. | FR-006, FR-055 |
| BR-088 | Original outstanding financial obligations and simplified financial obligations must both remain visible to authorised group members. | FR-056 |
| BR-089 | Confirmed group-level repayments must be accounted for against their underlying financial obligations so that individual expense settlement statuses remain accurate. | FR-068, FR-070 |
| BR-090 | Pending or rejected repayments and repayment corrections must not trigger changes to confirmed simplified debts. | FR-063, FR-066, FR-069 |
| BR-091 | Confirmed repayments and approved repayment corrections or cancellations must trigger the relevant balance and debt simplification recalculations. | FR-069 |
| BR-092 | Expenses must be classified as unsettled, partially settled or fully settled according to their remaining financial obligations. | FR-070 |
| BR-093 | Group Leaders have no additional authority to confirm, reject, modify or cancel repayments belonging to other members solely because of their administrative role. | FR-089, FR-094 |
| BR-094 | Repayment corrections and cancellations must not cause former group members to incur additional financial obligations while they remain outside the group. | FR-066, FR-093 |

### 3.8 Refund Management

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-095 | When a confirmed repayment exceeds the relevant outstanding financial obligation, the excess amount must be recorded as a refund owed to the repayment sender. | FR-073, FR-074 |
| BR-096 | Outstanding refunds must be displayed separately from ordinary outstanding debts. | FR-075 |
| BR-097 | Outstanding refunds must not be included in ordinary debt simplification calculations. | FR-076 |
| BR-098 | Both the refund sender and refund recipient must confirm a refund repayment before the corresponding refund obligation is reduced or considered settled. | FR-077, FR-078 |
| BR-099 | Members involved in pending refund approval requests cannot leave or be removed from the group until the requests have been resolved. | FR-014, FR-077 |
| BR-100 | A group cannot be deleted while any outstanding refund obligations remain. | FR-015, FR-074 |
| BR-101 | Refund records and their applicable modification histories must be retained for historical tracking and accountability. | FR-082 |

### 3.9 Historical Records and Privacy

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-102 | Current group members may view all expenses recorded within their group, regardless of whether they participated in a particular expense. | FR-038, FR-084 |
| BR-103 | Current group members may view expense names, total amounts, individual orders and prices, expense shares and outstanding financial balances. | FR-038, FR-056 |
| BR-104 | Individuals who have never belonged to a group must not have access to its expense, repayment or financial history records. | FR-090 |
| BR-105 | Members who join a group at a later date may view historical expenses recorded before they joined but cannot modify those expenses. | FR-084, FR-091 |
| BR-106 | Historical records associated with departing or removed members must be preserved. | FR-087 |
| BR-107 | Former members must retain read-only access to authorised historical records as they existed up to the point of their departure. | FR-085 |
| BR-108 | Former members must not access new financial records created after their departure unless they rejoin the group. | FR-092 |
| BR-109 | Former members must not modify or flag expenses, initiate repayments or perform group administrative actions within groups they have left. | FR-089, FR-092 |
| BR-110 | Expenses involving former members may only be modified or deleted if the established approval requirements are satisfied and the former members' financial positions remain unaffected. | FR-032, FR-093 |
| BR-111 | Former members must not incur additional financial obligations from a group while they remain outside that group. | FR-093 |
| BR-112 | A former member may rejoin a group only through an invitation from an existing Group Leader. | FR-018 |
| BR-113 | Rejoining a group restores access to its historical records, including records created during the member's absence. | FR-086 |
| BR-114 | Rejoining a group must not automatically assign financial obligations from expenses recorded during the member's absence. | FR-086, FR-093 |
| BR-115 | Settled expenses, deleted expenses, confirmed repayments, rejected repayments, cancelled repayments, refunds and financial modification histories must be retained for historical reference. | FR-079, FR-080, FR-081, FR-082, FR-083 |

### 3.10 Access Control and Financial Integrity

| ID | Business Rule | Related Requirement |
| ------ | ------------- | ------------------- |
| BR-116 | Group roles determine administrative permissions, while expense-specific and repayment-specific roles determine responsibilities for individual financial records. | FR-089 |
| BR-117 | A member may hold multiple administrative and financial roles simultaneously. | FR-089 |
| BR-118 | Permissions must be evaluated within the context of the relevant group, expense or repayment record. | FR-089, FR-090 |
| BR-119 | Membership restrictions, historical access restrictions and financial integrity requirements take precedence over permissions granted by individual roles. | FR-089, FR-090, FR-094 |
| BR-120 | Administrative privileges must not override financial approval requirements. | FR-094 |
| BR-121 | Other group members cannot unilaterally remove the outstanding financial obligations of a member who abandons their account or refuses to repay their debts. | FR-087, FR-094 |
| BR-122 | The application must not treat account abandonment, inactivity or lack of communication as evidence that a financial obligation has been settled. | FR-054, FR-087 |
| BR-123 | The application is responsible for calculating, recording and tracking financial obligations, but not for processing monetary transfers, verifying external bank transactions, determining which member is truthful or enforcing real-world debt repayments. | FR-054, FR-059, FR-063 |

### 3.11 Business Rules Summary

| Category | Business Rules | Total |
| -------- | -------------- | ----- |
| Account Management | BR-001 to BR-007 | 7 |
| Group Management | BR-008 to BR-024 | 17 |
| Expense Creation and Participation | BR-025 to BR-039 | 15 |
| Expense Splitting and Financial Calculations | BR-040 to BR-051 | 12 |
| Expense Modification and Deletion | BR-052 to BR-064 | 13 |
| Expense Disputes | BR-065 to BR-070 | 6 |
| Repayments and Debt Simplification | BR-071 to BR-094 | 24 |
| Refund Management | BR-095 to BR-101 | 7 |
| Historical Records and Privacy | BR-102 to BR-115 | 14 |
| Access Control and Financial Integrity | BR-116 to BR-123 | 8 |
| **Total** | | **123** |

These business rules establish the conditions under which application functionality may be performed. Outstanding business decisions that
require further clarification are documented separately in Section 7.



## 4. Constraints

Constraints represent limitations and boundaries within which the application must be designed, developed and operated.

| ID | Constraint | Reason |
| ------ | ---------- | ------ |
| CON-001 | The initial application is intended to be completed by end January. | The application is intended to be available for future graduation trip, and development time is somewhat limited. |
| CON-002 | The initial application shall focus on expense tracking, financial calculations and settlement recording rather than actual payment processing. | Integrating payment services introduces additional technical complexity and is outside the current project scope. |
| CON-003 | The initial application shall only support SGD and JPY. | These are the currencies required for the intended graduation trip. |
| CON-004 | Currency conversion shall use a fixed exchange rate established for the trip rather than continuously fluctuating exchange rates. | A fixed exchange rate simplifies financial calculations and avoids unnecessary complexity during the initial release. |
| CON-005 | The initial application shall require registered user accounts and shall not support guest mode. | Persistent user identities are necessary to maintain financial obligations, group memberships and historical records. |
| CON-006 | Expenses shall be organised within persistent groups rather than independently of groups. | Financial records for unrelated trips, activities and events must remain separated. |
| CON-007 | All actual monetary transfers shall take place outside the application. | The application is responsible for recording and tracking repayments rather than processing or transferring money. |
| CON-008 | The application shall rely on user confirmation of external monetary transfers rather than independently verifying bank transactions. | External payment verification is outside the current project scope. |
| CON-009 | Receipt scanning and automated extraction of receipt information shall not be included in the initial release. | These features require additional development and may be introduced after the baseline application has been completed. |
| CON-010 | Integration with external banking and payment applications shall not be included in the initial release. | Such integrations introduce additional security, technical and operational complexity. |
| CON-011 | The initial application shall be designed for a relatively small user base rather than large-scale public deployment. | The primary intended users are the developer and their friends, and the project is intended as a full-stack development learning experience. |
| CON-012 | The initial application is intended to operate with an available internet connection. Offline operation and synchronisation are not included in the proposed initial scope. | Supporting offline financial operations introduces additional synchronisation and conflict-resolution requirements. |
| CON-013 | The application shall not be responsible for enforcing real-world debt repayments or resolving interpersonal financial disagreements. | Financial agreements and actual repayments remain the responsibility of the users involved. |
| CON-014 | The application shall not attempt to identify whether multiple registered accounts belong to the same real-world individual. | Identity verification beyond the established account registration mechanism is outside the current project scope. |
| CON-015 | The application shall operate within applicable privacy and personal data protection requirements. | User information must be handled appropriately while preserving necessary financial records and accountability. |


## 5. Assumptions

Assumptions represent conditions that are expected to be true during the development and operation of the application. Unlike constraints,
assumptions may become invalid and may require existing requirements or design decisions to be reconsidered.

| ID | Assumption | Impact if Assumption Is Invalid |
| ------ | ---------- | ------------------------------- |
| ASM-001 | Group members generally have an existing level of trust with one another. | Members may deliberately provide inaccurate information, misuse dispute mechanisms or refuse to cooperate with financial approval requests. |
| ASM-002 | Users will truthfully record expense amounts, individual purchases and payment information. | The application may maintain mathematically consistent financial records that do not accurately reflect real-world transactions. |
| ASM-003 | Users will truthfully confirm whether recorded repayments and refunds have been made or received. | Incorrect confirmations may cause the application's recorded outstanding balances to differ from actual financial obligations. |
| ASM-004 | Users will communicate with one another when financial discrepancies or disputes arise. | Expense disputes and financial approval requests may remain unresolved indefinitely. |
| ASM-005 | Users are responsible for performing actual monetary transfers through external payment methods. | Outstanding debts may remain unpaid even when the application calculates and displays them correctly. |
| ASM-006 | All individuals participating in shared expenses are willing and able to register an account. | Expenses involving individuals without registered accounts cannot be represented using the current account and participation model. |
| ASM-007 | Users have access to an internet connection when using the application. | Users may be unable to create expenses, access financial records or confirm repayments while disconnected. |
| ASM-008 | The initial user base primarily consists of small groups of friends, students and travellers. | The established scalability and performance requirements may become insufficient if the application experiences significantly higher usage. |
| ASM-009 | Users have access to mobile phones, tablets or computers capable of running a supported web browser. | Additional compatibility requirements or alternative application interfaces may become necessary. |
| ASM-010 | SGD and JPY are sufficient for the financial transactions expected during the intended graduation trip. | Expenses involving additional currencies would require manual handling outside the application or an expansion of currency support. |
| ASM-011 | Users agree to use a fixed exchange rate for the duration of the trip. | Disagreements may arise when actual exchange rates differ significantly from the established rate. |
| ASM-012 | The relevant fixed exchange rate can be obtained and established before currency conversion functionality is used. | Currency conversion functionality may be unavailable or may require an alternative exchange rate determination process. |
| ASM-013 | Users have access to sufficient expense information, including total amounts, individual item prices and applicable GST or service charges. | Itemised splitting and financial calculations may be incomplete or require manual corrections. |
| ASM-014 | Users accept equal distribution of GST and service charges regardless of their individual order amounts. | Additional tax and service charge distribution methods may be required. |
| ASM-015 | Users accept small differences in individual expense shares caused by unavoidable rounding and random remainder allocation. | Alternative rounding policies or additional user configuration may be required. |
| ASM-016 | Users are willing to review and respond to expense, modification, repayment and refund approval requests. | Financial operations may remain pending indefinitely, preventing settlement or group departure. |
| ASM-017 | Users understand that an application's recorded financial obligation does not guarantee that a real-world repayment will occur. | Users may incorrectly expect the application to enforce repayment or recover unpaid debts. |
| ASM-018 | Users are able to resolve interpersonal disagreements independently of the application. | Additional dispute resolution or administrative intervention functionality may be requested. |
| ASM-019 | The initial user base will not require advanced receipt scanning, automated payment verification or direct payment processing. | The initial application may not satisfy users who expect greater automation. |
| ASM-020 | Users will not intentionally abandon accounts or create replacement accounts to avoid their financial responsibilities. | Existing financial obligations may remain unresolved indefinitely, even though the application preserves the relevant records. |
| ASM-021 | Users understand and accept that current group members can view the group's expense details, individual purchases and financial obligations. | Additional privacy controls or restrictions on expense visibility may become necessary. |

### 5.1 Accepted Risks

The following risks are acknowledged but are not intended to be fully
eliminated by the initial application:

- Users may deliberately record incorrect expense information.
- Users may falsely confirm external monetary transfers.
- Users may refuse to approve legitimate expenses or repayments.
- Users may misuse the expense flagging functionality to delay settlement.
- Users may abandon their accounts while outstanding financial
  obligations remain.
- Users may create new accounts without settling obligations associated
  with their previous accounts.
- Users may disagree with the established exchange rate, expense-splitting
  methods or rounding policies.
- Financial disputes may remain unresolved indefinitely.

The application shall mitigate these risks where possible through financial approval mechanisms, access-control restrictions, historical
record retention and consistent financial calculations. However, the application shall not guarantee the truthfulness of user-provided information or enforce real-world financial agreements.



## 6. Acceptance Criteria

### AC-001 — Accurate Expense Splitting and Rounding

**Related Requirements:** FR-039, FR-045, FR-051, FR-052, FR-053

**Related Business Rules:** BR-031, BR-040, BR-048, BR-049, BR-050, BR-051

#### Scenario 1: Equal expense splitting without a rounding remainder

- Given: An expense of SGD 90.00 involving three participants.
- When: The expense creator selects equal splitting.
- Then: Each participant is assigned an expense share of SGD 30.00.
- And: The combined expense shares equal SGD 90.00.

#### Scenario 2: Equal expense splitting with an SGD rounding remainder

- Given: An expense of SGD 100.00 involving three participants.
- When: The expense creator selects equal splitting.
- Then: Two participants are assigned SGD 33.33 each.
- And: One randomly selected participant is assigned SGD 33.34.
- And: The combined expense shares equal SGD 100.00.

#### Scenario 3: Equal expense splitting with a JPY rounding remainder

- Given: An expense of JPY 1,000 involving three participants.
- When: The expense creator selects equal splitting.
- Then: Two participants are assigned JPY 333 each.
- And: One randomly selected participant is assigned JPY 334.
- And: The combined expense shares equal JPY 1,000.

#### Scenario 4: Multiple rounding remainders

- Given: An expense of SGD 100.02 involving four participants.
- When: The expense creator selects equal splitting.
- Then: Two randomly selected participants are assigned SGD 25.01 each.
- And: The remaining two participants are assigned SGD 25.00 each.
- And: The combined expense shares equal SGD 100.02.

#### Scenario 5: Persistence of rounding allocations

- Given: An expense with a rounding remainder that has already been
  allocated to a participant.
- When: A user refreshes or reopens the unchanged expense.
- Then: The rounding remainder remains assigned to the same participant.
- And: The individual expense shares remain unchanged.

#### Scenario 6: Invalid manual expense splitting

- Given: An expense with a total amount of SGD 100.00.
- And: The manually specified participant shares are SGD 30.00,
  SGD 30.00 and SGD 30.00.
- When: A user attempts to submit the expense for confirmation.
- Then: The system rejects the submission.
- And: The system informs the user that the individual expense shares
  do not equal the total expense amount.
- And: No outstanding financial balances are affected.


### AC-002 — Expense Confirmation and Financial Balance Updates

**Related Requirements:** FR-023, FR-025, FR-026, FR-027, FR-046

**Related Business Rules:** BR-032, BR-035, BR-036, BR-037, BR-038

#### Scenario 1: All financially affected members approve an expense

- Given: A group containing Members A, B and C.
- And: Member A pays SGD 90.00 for an expense.
- And: Members A, B and C are each assigned an expense share of SGD 30.00.
- And: All members initially have no outstanding financial obligations.
- When: Member A confirms the payment amount and individual expense share.
- And: Members B and C confirm their respective expense shares.
- Then: The expense becomes confirmed.
- And: Member B owes Member A SGD 30.00.
- And: Member C owes Member A SGD 30.00.
- And: Member A is owed a total of SGD 60.00.

#### Scenario 2: An expense remains pending

- Given: Member A creates an expense of SGD 90.00 involving
  Members A, B and C.
- And: Member A confirms the payment and individual expense share.
- And: Member B confirms their expense share.
- When: Member C has not responded to the expense approval request.
- Then: The expense remains pending.
- And: The expense is not included in confirmed outstanding balances.

#### Scenario 3: An affected member rejects an expense

- Given: An expense is awaiting approval from all financially
  affected members.
- When: One affected member rejects their assigned expense share.
- Then: The expense is not confirmed.
- And: The outstanding financial balances remain unchanged.
- And: The expense creator may revise and resubmit the expense
  or cancel it.

#### Scenario 4: Invalid payment allocation involving multiple payers

- Given: An expense with a total amount of SGD 100.00.
- And: Member A is recorded as having paid SGD 40.00.
- And: Member B is recorded as having paid SGD 50.00.
- When: The expense creator attempts to submit the expense for
  confirmation.
- Then: The system rejects the submission.
- And: The system informs the creator that the combined payment amounts
  do not equal the total expense amount.
- And: No outstanding financial balances are affected.


### AC-003 — Expense Modification and Financial Approval

**Related Requirements:** FR-028, FR-029, FR-031, FR-032, FR-072

**Related Business Rules:** BR-054, BR-055, BR-059, BR-060, BR-061, BR-063

#### Scenario 1: Approved expense modification

- Given: A confirmed expense of SGD 100.00 paid entirely by Member A.
- And: Members A and B each have an expense share of SGD 50.00.
- And: Member B has an outstanding obligation of SGD 50.00 to Member A.
- And: No repayments have been made for this expense.
- When: The expense creator submits a modification request changing
  Member A's expense share to SGD 60.00 and Member B's expense share
  to SGD 40.00.
- And: Both financially affected members approve the modification.
- Then: The expense is updated with the approved expense shares.
- And: Member B's outstanding obligation to Member A becomes SGD 40.00.
- And: The original expense information and modification history
  are preserved.

#### Scenario 2: Modification awaiting approval

- Given: A confirmed expense where Member B owes Member A SGD 50.00.
- And: A modification request proposes reducing Member B's obligation
  to SGD 40.00.
- When: Only Member A approves the modification request.
- Then: The modification request remains pending.
- And: Member B's confirmed outstanding obligation remains SGD 50.00.

#### Scenario 3: Rejected expense modification

- Given: A confirmed expense where Member B owes Member A SGD 50.00.
- And: A modification request proposes changing the expense shares.
- When: Member B rejects the modification request.
- Then: The original expense remains unchanged.
- And: Member B's outstanding obligation remains SGD 50.00.
- And: The modification request does not affect confirmed balances.

#### Scenario 4: Conflicting modification requests

- Given: An expense already has a pending modification request.
- When: An authorised member attempts to initiate another modification
  or deletion request for the same expense.
- Then: The system rejects the new request.
- And: The existing pending request remains unchanged.

#### Scenario 5: Unauthorised modification by a Group Leader

- Given: A Group Leader belongs to a group containing a confirmed expense.
- And: The expense contains financial obligations involving other members.
- When: The Group Leader attempts to directly modify the expense without
  obtaining the required approvals.
- Then: The system rejects the direct modification.
- And: The original expense and outstanding balances remain unchanged.

#### Scenario 6: Modification of a fully settled expense

- Given: An expense is fully settled and has no remaining financial
  obligations.
- When: An expense creator or Group Leader attempts to directly modify
  or delete the expense.
- Then: The system rejects the operation.
- And: The expense remains available as a read-only historical record.


### AC-004 — Repayment Confirmation and Financial Balance Updates

**Related Requirements:** FR-059, FR-060, FR-061, FR-062, FR-063,
FR-070, FR-073, FR-074, FR-075, FR-076, FR-078

**Related Business Rules:** BR-073, BR-075, BR-076, BR-077, BR-084,
BR-092, BR-095, BR-096, BR-097, BR-098

#### Scenario 1: Confirmed partial repayment

- Given: Member A owes Member B SGD 100.00 for a confirmed expense.
- When: Member A records a repayment of SGD 40.00 made outside
  the application.
- And: Both Member A and Member B confirm the repayment.
- Then: The repayment becomes confirmed.
- And: Member A's outstanding obligation to Member B becomes SGD 60.00.
- And: The corresponding expense becomes partially settled.

#### Scenario 2: Pending repayment

- Given: Member A owes Member B SGD 100.00.
- When: Member A creates and confirms a repayment record of SGD 40.00.
- And: Member B has not confirmed the repayment.
- Then: The repayment remains pending.
- And: Member A's confirmed outstanding obligation remains SGD 100.00.

#### Scenario 3: Rejected repayment

- Given: Member A owes Member B SGD 100.00.
- And: Member A creates a repayment record of SGD 40.00.
- When: Member B rejects the repayment record.
- Then: The repayment is classified as rejected.
- And: Member A's outstanding obligation remains SGD 100.00.
- And: The rejected repayment record is retained for historical reference.

#### Scenario 4: Full settlement of an expense

- Given: Member A owes Member B SGD 60.00 for an expense.
- And: This is the only remaining financial obligation for that expense.
- When: Member A records a repayment of SGD 60.00.
- And: Both parties confirm the repayment.
- Then: Member A's outstanding obligation becomes SGD 0.00.
- And: The corresponding expense becomes fully settled.
- And: The expense remains available as a read-only historical record.

#### Scenario 5: Confirmed overpayment

- Given: Member A owes Member B SGD 100.00.
- When: Member A records a repayment of SGD 120.00.
- And: Both parties confirm the repayment.
- Then: Member A's original outstanding obligation becomes SGD 0.00.
- And: A separate refund obligation of SGD 20.00 is recorded from
  Member B to Member A.
- And: The refund is displayed separately from ordinary outstanding debts.
- And: The refund is excluded from ordinary debt simplification.

#### Scenario 6: Refund confirmation

- Given: Member B owes Member A a refund of SGD 20.00.
- When: Member B records a refund repayment of SGD 20.00.
- And: Both parties confirm the refund repayment.
- Then: The outstanding refund obligation becomes SGD 0.00.
- And: The refund repayment remains available in the historical records.


### AC-005 — Group Departure and Member Removal

**Related Requirements:** FR-012, FR-013, FR-014, FR-016, FR-017,
FR-085, FR-087

**Related Business Rules:** BR-013, BR-015, BR-016, BR-017, BR-018,
BR-019, BR-020, BR-021, BR-023, BR-024, BR-107

#### Scenario 1: Eligible member voluntarily leaves a group

- Given: A group member has no outstanding financial obligations,
  outstanding refunds or pending financial approval requests.
- When: The member requests to leave the group.
- Then: The system allows the member to leave.
- And: The member becomes a former group member.
- And: Existing financial records are preserved.
- And: The former member retains authorised read-only historical access.

#### Scenario 2: A member with outstanding debt attempts to leave

- Given: Member A owes Member B SGD 50.00.
- When: Member A attempts to leave the group.
- Then: The system rejects the departure.
- And: Member A remains a current group member.
- And: Member A's outstanding obligation remains SGD 50.00.

#### Scenario 3: A member who is owed money attempts to leave

- Given: Member A is owed SGD 50.00 by Member B.
- When: Member A attempts to leave the group.
- Then: The system rejects the departure.
- And: Member A remains a current group member.
- And: Member B's financial obligation remains unchanged.

#### Scenario 4: A member has a zero net balance but unsettled obligations

- Given: Member A owes Member B SGD 50.00.
- And: Member C owes Member A SGD 50.00.
- And: Member A has a net financial balance of SGD 0.00.
- And: Member A's involvement in the underlying obligations has not
  been eliminated through confirmed debt simplification.
- When: Member A attempts to leave the group.
- Then: The system rejects the departure.
- And: Both outstanding financial obligations remain unchanged.

#### Scenario 5: A member has a pending financial approval request

- Given: Member A has no confirmed outstanding financial obligations.
- And: Member A is involved in a pending expense approval request.
- When: Member A attempts to leave the group.
- Then: The system rejects the departure.
- And: The system informs Member A that the pending approval request
  must be resolved before departure.

#### Scenario 6: A member has an outstanding refund

- Given: Member A has no outstanding ordinary debts.
- And: Member A is owed an outstanding refund of SGD 20.00.
- When: Member A attempts to leave the group.
- Then: The system rejects the departure.
- And: The outstanding refund remains recorded.

#### Scenario 7: A Group Leader attempts to remove an ineligible member

- Given: Member A has an outstanding financial obligation of SGD 50.00.
- And: Member B is a Group Leader.
- When: Member B attempts to remove Member A from the group.
- Then: The system rejects the removal.
- And: Member A remains a current group member.
- And: Member A's financial obligations remain unchanged.

#### Scenario 8: The last Group Leader leaves a group

- Given: A group contains one Group Leader and three Regular Members.
- And: The Group Leader has satisfied all financial departure
  requirements.
- And: The Group Leader has not appointed a successor.
- When: The Group Leader leaves the group.
- Then: One remaining member is randomly assigned the Group Leader role.
- And: The group remains active.
- And: The financial records of all remaining members remain unchanged.

#### Scenario 9: The last remaining member leaves a group

- Given: A group contains only one remaining member.
- And: The member has satisfied all financial departure requirements.
- When: The member leaves the group.
- Then: The group is automatically archived.
- And: Existing historical financial records are preserved.


### 6.1 Acceptance Criteria Summary

| ID | Area | Primary Requirements Verified | Number of Scenarios |
| ------ | ---- | ----------------------------- | ------------------- |
| AC-001 | Expense splitting and rounding | FR-039, FR-045, FR-051, FR-052, FR-053 | 6 |
| AC-002 | Expense confirmation | FR-023, FR-025, FR-026, FR-027, FR-046 | 4 |
| AC-003 | Expense modification and financial approval | FR-028, FR-029, FR-031, FR-032, FR-072 | 6 |
| AC-004 | Repayment confirmation and financial balances | FR-059 to FR-063, FR-070, FR-073 to FR-076, FR-078 | 6 |
| AC-005 | Group departure and member removal | FR-012, FR-013, FR-014, FR-016, FR-017, FR-085, FR-087 | 9 |
| **Total** | | | **31** |

The acceptance criteria focus on critical financial operations and
restrictions that must behave correctly for the application to maintain
accurate and trustworthy financial records.

Additional acceptance criteria and test cases may be established
during the system design, implementation and testing stages.



## 7. Outstanding Decisions

The following decisions remain unresolved following the project definition, stakeholder analysis and requirements analysis stages.
These decisions must be addressed before implementing their respective functionality.

### 7.1 Outstanding Decisions Register

| ID | Issue | Status |
| ------ | ----- | ------- |
| OD-01 | Expense share redistribution after participant changes | Pending |
| OD-02 | Approval invalidation following financial changes | Pending |
| OD-03 | Group deletion involving pending financial requests | Pending |
| OD-04 | Allocation of group-level repayments to individual expenses | Pending |
| OD-05 | Historical access following subsequent expense corrections | Pending |
| OD-06 | Settlement status following repayment corrections or cancellations | Pending |
| OD-07 | Interaction between disputed expenses and debt simplification | Pending |
| OD-08 | Identification and prevention of duplicate repayment records | Pending |
| OD-09 | Confirmation process for debt simplification | Pending |
| OD-10 | Definition of financially affected members | Pending |
| OD-11 | Concurrent financial operations and approval requests | Pending |
| OD-12 | Expense dispute resolution authority and procedure | Pending |
| OD-13 | Fixed exchange rate establishment and currency settlement rules | Pending |
| OD-14 | Shared items in itemised expense splitting | Pending |
| OD-15 | Debt simplification optimisation objective | Pending |
| OD-16 | Group deletion and historical record accessibility | Pending |
| OD-17 | Corrections involving existing overpayments and refunds | Pending |
| OD-18 | Account deactivation, deletion and personal information retention | Pending |
| OD-19 | Financial approval reminders | Pending |
| OD-20 | Pending repayments and projected outstanding balances | Pending |
| OD-21 | GST and service charge calculation behaviour | Pending |
| OD-22 | Validation of financial amounts and expense inputs | Pending |
| OD-23 | Debt simplification recalculation triggers | Pending |
| OD-24 | Leadership transfer and automatic leadership reassignment | Pending |
| OD-25 | Financial approval request cancellation and expiration | Pending |

### 7.2 Outstanding Decision Details

#### OD-01 — Expense Share Redistribution After Participant Changes

**Related Requirements:** FR-024, FR-042, FR-045

**Issue:**

Participants may customise their expense shares or exclude themselves
before an expense is confirmed. However, the combined expense shares
must still equal the total expense amount.

**Example:**

An expense of SGD 90.00 is initially divided equally among Members
A, B and C, with each assigned SGD 30.00.

Member C changes their expense share to SGD 0.00.

The remaining SGD 30.00 must be accounted for before the expense
can be confirmed.

**Decision Required:**

- Should the remaining amount be automatically redistributed among
  the other participants?
- Should the expense creator be responsible for manually reallocating
  the remaining amount?
- Should redistribution behaviour depend on the selected splitting method?


#### OD-02 — Approval Invalidation Following Financial Changes

**Related Requirements:** FR-024, FR-025, FR-026, FR-031, FR-032

**Issue:**

An expense or financial approval request may be changed after one
or more financially affected members have already approved it.

**Example:**

Members A and B approve their respective expense shares.

Member C subsequently changes their expense share, which affects
the overall expense allocation.

**Decision Required:**

- Should all previous approvals be invalidated when financial
  information changes?
- Should only approvals belonging to affected members be invalidated?
- Which changes require renewed approval?
- Can pending modification requests themselves be edited, or must
  they be cancelled and resubmitted?


#### OD-03 — Group Deletion Involving Pending Financial Requests

**Related Requirements:** FR-014, FR-015

**Issue:**

A group cannot be deleted while unsettled financial obligations
remain. However, pending financial requests may exist without
contributing to confirmed outstanding balances.

**Example:**

A group has no confirmed outstanding debts, but an expense is
awaiting approval from several members.

A Group Leader attempts to delete the group.

**Decision Required:**

- Should pending expenses, repayments, refunds and modification
  requests prevent group deletion?
- Must all pending requests be resolved or cancelled before
  group deletion?
- Should unresolved disputes also prevent group deletion?


#### OD-04 — Allocation of Group-Level Repayments to Individual Expenses

**Related Requirements:** FR-058, FR-068, FR-070

**Issue:**

Users may repay overall simplified financial obligations instead
of settling specific expenses. The system must determine how
these repayments affect individual expense settlement statuses.

**Example:**

Member A owes SGD 30.00 for Lunch and SGD 50.00 for Dinner.

Member A makes a group-level repayment of SGD 40.00.

**Decision Required:**

- Should the repayment be allocated to the oldest expense first?
- Should it be distributed proportionally across outstanding expenses?
- Should users manually select the expenses to which the repayment applies?
- How should repayments be allocated when debt simplification changes
  the repayment recipient from the original expense payer?


#### OD-05 — Historical Access Following Subsequent Expense Corrections

**Related Requirements:** FR-083, FR-085, FR-086, FR-092, FR-093

**Issue:**

Former members retain read-only access to historical records as they
existed at the point of their departure. Expenses may subsequently
be modified by remaining group members.

**Example:**

Member A leaves a group after settling all financial obligations.

An expense involving Member A is subsequently corrected without
changing Member A's financial position.

**Decision Required:**

- How should the historical version visible to Member A be preserved?
- Should former members be informed that a later modification exists
  without receiving access to its details?
- How should historical views and modification histories behave if
  Member A rejoins the group?


#### OD-06 — Settlement Status Following Repayment Corrections or Cancellations

**Related Requirements:** FR-065, FR-066, FR-069, FR-070, FR-072

**Issue:**

Fully settled expenses are read-only, but confirmed repayments
may be corrected or cancelled through mutual approval.

**Example:**

An expense becomes fully settled following a confirmed repayment.

The repayment is subsequently cancelled with approval from both parties.

**Decision Required:**

- Should the affected expense return to an unsettled or partially
  settled status?
- Should a fully settled expense become editable again if its
  underlying financial obligation is reopened?
- How should previous settlement statuses remain available
  in historical records?
- What happens if an affected member has already left the group?


#### OD-07 — Interaction Between Disputed Expenses and Debt Simplification

**Related Requirements:** FR-037, FR-055, FR-058, FR-068

**Issue:**

Disputed expenses cannot be settled, but their previously confirmed
financial obligations remain unchanged.

These obligations may contribute to simplified group debts.

**Example:**

Member A owes Member B SGD 50.00 for a disputed expense.

Member B owes Member C SGD 50.00 for another expense.

Ordinary debt simplification may suggest that Member A repay
Member C directly.

**Decision Required:**

- Should disputed financial obligations be excluded from debt
  simplification calculations?
- Should the system distinguish between total outstanding balances
  and currently settleable balances?
- How should group-level repayments avoid settling disputed expenses
  indirectly?


#### OD-08 — Identification and Prevention of Duplicate Repayment Records

**Related Requirements:** FR-059, FR-061, FR-067

**Issue:**

A single real-world monetary transfer must not be recorded multiple
times. However, multiple legitimate repayments may involve identical
amounts and participants.

**Example:**

Member A transfers SGD 20.00 to Member B.

Both members independently create a repayment record for that transfer.

Alternatively, Member A may have legitimately transferred SGD 20.00
to Member B on two separate occasions.

**Decision Required:**

- What information should be used to identify potential duplicate
  repayment records?
- Should possible duplicates be automatically rejected or flagged
  for user review?
- Should users provide external transaction references or transfer dates?
- How should the system prevent duplicate processing of the same
  application request while allowing separate legitimate repayments?


#### OD-09 — Confirmation Process for Debt Simplification

**Related Requirements:** FR-013, FR-014, FR-055, FR-056, FR-058

**Issue:**

Members may leave a group if confirmed debt simplification has
eliminated their involvement in outstanding repayments.

However, the confirmation process for debt simplification has
not been established.

**Example:**

Member A owes Member B SGD 50.00.

Member C owes Member A SGD 50.00.

Debt simplification proposes that Member C repay Member B directly,
eliminating Member A's involvement.

**Decision Required:**

- Should debt simplification occur automatically?
- Should affected members approve changes to repayment recipients?
- Should simplified debts be treated as repayment recommendations
  or formally reassigned financial obligations?
- At what point should Member A become eligible to leave the group?


#### OD-10 — Definition of Financially Affected Members

**Related Requirements:** FR-025, FR-026, FR-031, FR-032

**Issue:**

Expense creation, modification and deletion require approval from
all financially affected members. However, the exact definition
of a financially affected member requires clarification.

**Example:**

A confirmed expense is modified in a way that changes the expense
shares of Members A and B but does not change Member C's share.

However, Member C's payment amount or simplified repayment
recipient may be affected.

**Decision Required:**

- Should financially affected members include only members whose
  expense shares or payment amounts change?
- Should members whose outstanding obligations or repayment
  recipients change also be included?
- Should all original expense participants approve every
  financial modification?
- How should approval requirements be determined when participants
  are added to or removed from a confirmed expense?


#### OD-11 — Concurrent Financial Operations and Approval Requests

**Related Requirements:** FR-032, FR-061, FR-063, FR-066, FR-071

**Issue:**

Multiple users may perform financial operations that affect the
same expense or outstanding obligation simultaneously.

**Example:**

Member A owes Member B SGD 50.00.

A repayment of SGD 50.00 is awaiting confirmation while an expense
modification request proposes reducing the outstanding obligation
to SGD 30.00.

**Decision Required:**

- Should repayment operations be allowed while an expense
  modification request is pending?
- Should expense modifications be allowed while related repayments
  are awaiting confirmation?
- How should pending requests be revalidated after another
  financial operation changes the relevant balances?
- Should financial operations be restricted temporarily when
  conflicting requests exist?


#### OD-12 — Expense Dispute Resolution Authority and Procedure

**Related Requirements:** FR-035, FR-036, FR-037

**Issue:**

Any current group member may flag an expense, and the relevant
payers are responsible for responding. However, the process for
formally resolving the dispute has not been defined.

**Example:**

Member A flags an expense created and paid by Member B.

Member B believes the expense is correct and does not agree
with Member A's complaint.

**Decision Required:**

- Who has the authority to mark a dispute as resolved?
- Must the member who flagged the expense approve its resolution?
- Can a member withdraw their own dispute?
- Can multiple members flag the same expense independently?
- How should multiple unresolved disputes affecting the same
  expense be handled?


#### OD-13 — Fixed Exchange Rate Establishment and Currency Settlement Rules

**Related Requirements:** FR-047, FR-048, FR-049, FR-050

**Issue:**

The application supports SGD and JPY, with separately maintained
balances and a fixed exchange rate established for the trip.

The detailed exchange rate and settlement rules have not yet
been defined.

**Example:**

Member A owes Member B JPY 10,000 but wishes to repay the
equivalent amount in SGD.

**Decision Required:**

- Who is responsible for establishing the fixed exchange rate?
- Should the exchange rate be configured individually for each group?
- What exchange rate source should be used?
- Can the exchange rate be modified after expenses have been confirmed?
- Is currency conversion for display purposes only, or should
  cross-currency repayments be supported?
- How should currency conversion rounding differences be handled?


#### OD-14 — Shared Items in Itemised Expense Splitting

**Related Requirements:** FR-039, FR-040, FR-041, FR-042

**Issue:**

Itemised expense splitting allows individual items to be assigned
to participants. However, items may be shared by multiple participants.

**Example:**

Members A, B and C order individual meals.

Members A and B also share a side dish costing SGD 10.00.

**Decision Required:**

- Can a single item be assigned to multiple participants?
- Should shared items be divided equally among their consumers?
- Should users be allowed to specify unequal shares of a shared item?
- How should item-level rounding remainders be allocated?


#### OD-15 — Debt Simplification Optimisation Objective

**Related Requirements:** FR-055, FR-056, FR-058

**Issue:**

The application is intended to reduce unnecessary financial
transfers. However, the exact optimisation objective for debt
simplification has not been established.

**Decision Required:**

- Must the application guarantee the mathematically minimum
  possible number of repayments?
- Is a practical reduction in the number of repayments sufficient
  for the initial release?
- Should the system prioritise fewer repayments or maintaining
  original debtor-creditor relationships?
- Should users be able to choose between original and simplified
  repayment arrangements?


#### OD-16 — Group Deletion and Historical Record Accessibility

**Related Requirements:** FR-015, FR-017, FR-079, FR-084, FR-085, FR-087

**Issue:**

Group Leaders may delete eligible groups, while historical financial
records must be preserved for accountability.

The distinction between group deletion and group archival requires
further clarification.

**Decision Required:**

- Should group deletion permanently remove the group or mark
  it as inactive?
- Should deleted groups remain visible in users' historical records?
- Should former members retain access after a group is deleted?
- Can an archived or deleted group be restored?
- Who should have authority to restore an archived group?


#### OD-17 — Corrections Involving Existing Overpayments and Refunds

**Related Requirements:** FR-065, FR-066, FR-073, FR-074, FR-077, FR-078

**Issue:**

Confirmed overpayments create separate refund obligations. Subsequent
repayment corrections may affect refunds that have already been
partially or fully returned.

**Example:**

Member A owes Member B SGD 100.00.

Member A records and confirms a repayment of SGD 120.00.

Member B subsequently returns the SGD 20.00 overpayment.

The original repayment is later corrected to SGD 110.00.

**Decision Required:**

- How should previously confirmed refunds be accounted for when
  an original repayment is corrected?
- Should repayment corrections be restricted while related refund
  requests are pending?
- Can refund records themselves be corrected or cancelled?
- Should additional refund or ordinary debt obligations be created
  when historical repayments and refunds no longer balance?


#### OD-18 — Account Deactivation, Deletion and Personal Information Retention

**Related Requirements:** FR-003, FR-004, FR-005, FR-087, FR-095

**Issue:**

Financial records must be preserved when users deactivate or
delete their accounts. However, the specific account lifecycle
and personal information retention procedures have not been established.

**Decision Required:**

- Should account deactivation be included in the initial release?
- Can deactivated users reactivate their accounts?
- Can deactivated users continue to respond to financial
  approval requests?
- What information must be removed or retained after account deletion?
- How should deleted accounts appear in historical financial records?
- How should historical record retention be reconciled with applicable
  personal data protection requirements?


#### OD-19 — Financial Approval Reminders

**Related Requirements:** FR-034

**Issue:**

Affected members who have not responded to pending expense
modification or deletion requests must receive reminders.

The reminder mechanism has not been established.

**Decision Required:**

- Should reminders be sent through in-application notifications,
  email or another method?
- Should reminders be generated automatically or manually?
- How frequently should reminders be sent?
- Should reminder functionality also apply to pending expense,
  repayment and refund approval requests?
- Should users be allowed to disable or configure reminders?


#### OD-20 — Pending Repayments and Projected Outstanding Balances

**Related Requirements:** FR-054, FR-056, FR-063, FR-064

**Issue:**

Pending repayments do not affect actual outstanding balances.
However, the application may display projected balances separately.

**Decision Required:**

- Should projected outstanding balances be included in the
  initial release?
- Should projected balances account for all pending financial
  operations or only pending repayments?
- Should multiple pending repayments against the same obligation
  be included in projected balances?
- How should the application communicate the uncertainty associated
  with projected financial balances?


#### OD-21 — GST and Service Charge Calculation Behaviour

**Related Requirements:** FR-041, FR-043, FR-044, FR-045

**Issue:**

GST and service charges are distributed equally among expense
participants. However, the method used to determine the total
GST and service charge amounts has not been established.

**Decision Required:**

- Should users enter GST and service charge amounts directly?
- Should users enter percentages and allow the system to calculate
  the corresponding amounts?
- If both methods are supported, which value takes precedence?
- How should the calculation order be determined when one charge
  applies to an amount that already includes another charge?
- How should tax-inclusive item prices be handled?
- Should users be able to exclude certain charges when they are
  already included in the expense total?


#### OD-22 — Validation of Financial Amounts and Expense Inputs

**Related Requirements:** FR-021, FR-023, FR-039, FR-042, FR-045, FR-046

**Issue:**

The application must reject invalid financial allocations.
However, the full set of permitted financial input values
has not been defined.

**Decision Required:**

- Are expenses with a total amount of zero permitted?
- Are negative expense amounts or negative individual shares permitted?
- Must every expense contain at least one payer and one participant
  with a positive financial amount?
- Should expenses involving only one member be permitted?
- What are the maximum permitted expense amounts?
- Should discounts be represented as separate financial adjustments
  or incorporated into individual item prices?


#### OD-23 — Debt Simplification Recalculation Triggers

**Related Requirements:** FR-026, FR-032, FR-055, FR-063, FR-069

**Issue:**

The application must recalculate simplified debts following
confirmed repayments and approved repayment corrections.

However, other financial operations may also change the
underlying financial obligations.

**Decision Required:**

- Should debt simplification be recalculated immediately after
  a new expense is confirmed?
- Should recalculation occur automatically following approved
  expense modifications and deletions?
- Should users be able to manually request debt simplification?
- Should simplification results be stored or recalculated when viewed?
- How should existing repayment recommendations and pending
  repayments be handled when simplified debts change?


#### OD-24 — Leadership Transfer and Automatic Leadership Reassignment

**Related Requirements:** FR-011, FR-013, FR-016

**Issue:**

Group Leaders may appoint other leaders, and leadership is randomly
reassigned when the last Group Leader leaves without selecting
a successor.

However, the detailed leadership transfer process has not
been established.

**Decision Required:**

- Must a Regular Member accept their promotion to Group Leader?
- Can a member refuse automatically assigned leadership?
- Can a Group Leader demote themselves if another Group Leader remains?
- What happens when the randomly selected successor has
  a deactivated account?
- Should leadership reassignment be restricted to active
  and eligible group members?


#### OD-25 — Financial Approval Request Cancellation and Expiration

**Related Requirements:** FR-026, FR-027, FR-033, FR-062, FR-065, FR-066

**Issue:**

Financial approval requests may remain pending indefinitely when
affected members do not respond. Cancellation and expiration rules
have not been fully established for all request types.

**Decision Required:**

- Should pending expense creation requests have an expiration date?
- Who may cancel pending expense creation, repayment and refund requests?
- Should repayment correction and cancellation requests be
  withdrawable before both parties approve them?
- Should expired requests be classified as cancelled, rejected
  or another status?
- How should long-term unresolved requests affect group departure
  and account deletion?


### 7.3 Outstanding Decisions Summary

All outstanding decisions are currently marked as Pending.

The possible approaches described in this section represent
unresolved alternatives rather than approved business rules.

When an outstanding decision is resolved:

1. Record the selected approach and the reasoning behind it.
2. Update the affected functional requirements.
3. Update the affected business rules.
4. Update the relevant non-functional requirements, where necessary.
5. Establish or update the corresponding acceptance criteria.
6. Update the relevant roles and permissions, where necessary.
7. Mark the outstanding decision as Resolved.

Outstanding decisions should be resolved before implementing
functionality that depends on them.
