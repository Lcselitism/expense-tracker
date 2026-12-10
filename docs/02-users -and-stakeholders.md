# Users and Stakeholders

## 1. Stakeholder Identification

Developers:
    Interest/Needs: Expense trackers needs to be trustworthy, reliable and fair so users feel comfortable in splitting expenses without errors or loopholes

    Responsibility: Ensures applications runs smoothly, edge cases are taken care of (user cannot find ways to trick the system), ensure expenses are correctly calculated and split

    Impact if system fails: Users will complain and people will not use the application, loss of user trust


Users: (Students/Friends/People in general who want to keep track of expenses)
    Interest/Needs: Expense tracker needs to be easy to use compared to manually calculating, needs to maintain privacy and not make errors when splitting expenses

    Responsibility: Using the applications and its features to split expenses

    Impact if system fails: Users may end up overpaying or underpaying the wrong amount to each other or they may end up making more transfers, making it more complicated, causing them to lose trust and return to manual tracking.




## 2. User Accounts and Registration

At this point, I think that we will just use user registration without guest mode. This means that we will store every account as an actual account. The reason for this is because my goal for this application at this stage is not to scale to a large user base. Hence, we will ignore guest mode for now. Anybody using this application can use the applications full features but they must register an account. As such, we can store all user information from any accounts created. When we are going to scale up then we can consider adding guest mode for simplified accesss. In this case, we assume that all participants are registered users.




## 3. Group Ownership and Management

**Group Roles & Permissions**

All registered users have equal rights to create groups and log shared expenses. Upon creating a group, the creator is automatically assigned the Group Leader role, while invited participants join as Regular Members. Regular Members can create and split expenses within the group but cannot modify group settings or manage group membership. Group Leaders have additional administrative privileges, including renaming the group, inviting and removing members, promoting Regular Members to Group Leaders, demoting other Group Leaders, initiating expense deletion requests and deleting the group. A group may have multiple Group Leaders, all of whom possess equal administrative authority. However, every active group must have at least one Group Leader. Regardless of their role, members cannot leave or be removed from a group while they have unsettled financial obligations, whether they owe money or are owed money. Similarly, a group cannot be deleted while any unsettled financial obligations remain. If the last Group Leader leaves without designating a successor, leadership is automatically reassigned at random to one of the remaining members. When the last remaining member leaves, the group is automatically archived to preserve historical expense records.

**Expense Creation & Participation**

Group membership does not automatically imply participation in every expense. During expense creation, the expense creator may select the participating members and customise their individual expense shares. Members who are not involved in an expense may be excluded or have their expense share set to zero. The sum of all individual expense shares must equal the total expense amount. Newly created expenses require approval from all financially affected members before they are confirmed and reflected in the group's outstanding balances. Members may reject an expense if they believe that it is inaccurate or that they have been incorrectly included. If any affected member rejects the expense, the expense creator must revise and resubmit it for approval or cancel it.

**Expense Modification & Deletion**

Group Leaders and expense creators may initiate requests to modify or delete existing expenses. Members may also request changes to their own expense participation or individual expense share, including removing themselves from an expense or setting their share to zero. Any modification or deletion that affects members' financial obligations requires approval from all financially affected members. Only one pending modification or deletion request may exist per expense at any given time to prevent conflicting changes. The request initiator may cancel the request while it is pending. Reminders will be sent to affected members who have yet to respond. If a member does not respond, the request remains pending, and their lack of response is not considered approval. If any affected member rejects the request, the original expense remains unchanged. Pending requests do not affect existing balances until all required approvals have been obtained. Deleted expenses and modification records are retained for historical tracking and accountability.

**Expense Settlement & Financial Integrity**

Expenses that have been partially or fully settled are labelled accordingly to inform members of their settlement status. Partially settled expenses may be modified or deleted through the approval process, provided that existing payments are accounted for when recalculating financial obligations. Fully settled expenses become read-only historical records and cannot be modified or deleted. Members cannot leave or be removed from a group while they have unsettled financial obligations or are involved in pending expense approval requests. All financial and administrative restrictions must be enforced by the system to prevent members, including Group Leaders, from exploiting their privileges, manipulating balances or avoiding outstanding financial obligations.



## 4. Expense Ownership and Responsibilities

**Expense Ownership and Multiple Payers**

Any Group Leader or Regular Member may create an expense, provided that they belong to the group and are involved in the expense. The expense creator, payer and participant are treated as separate roles, and a member may hold multiple roles simultaneously. An expense may have one or multiple payers, and a payer does not necessarily need to be a consumer of the expense. For example, a member may pay for an entire meal on behalf of other members while having an individual expense share of zero. The combined amounts paid by all payers and the combined expense shares of all participants must each equal the total expense amount. Individual payers cannot unilaterally modify another payer's recorded payment amount.

**Expense Confirmation and Participation**

Expenses require confirmation from all financially affected members before they are officially recorded in the group's outstanding balances. If there are multiple payers, every payer must confirm their respective payment amounts. Participants must also confirm that their assigned expense shares are correct. Before an expense is confirmed, members may exclude themselves from the expense or set their individual expense share to zero without requiring approval from a Group Leader. However, once an expense has been confirmed, any changes to expense participation, payment amounts or individual expense shares must follow the modification approval process established in Question 3. Members may transfer money to the relevant repayment recipients outside the application, and repayments are considered confirmed once the recipients acknowledge receipt.

**Expense Modification, Deletion and History**

Expense modification and deletion follow the permissions and approval mechanisms established in Question 3. Group Leaders cannot unilaterally modify or delete expenses that affect other members' financial obligations. Partially settled expenses may be modified or deleted through the approval process, provided that previous repayments are accounted for when recalculating outstanding financial obligations. Fully settled expenses cannot be modified or deleted and are retained as read-only historical records. Members can also view the modification history of an expense for transparency and accountability.

**Expense Visibility and Privacy**

All members of a group may view expenses recorded within that group, regardless of whether they participated in a particular expense. This includes expense names, total amounts, individual orders and prices, individual expense shares and outstanding balances. Members who did not participate in an expense will have an expense share of zero. Individuals outside the group cannot access any of the group's expense information. Members who join a group at a later date may view historical expenses recorded before they joined but cannot modify those expenses. To maintain financial transparency, the application displays both the original financial obligations and the simplified debts, allowing members to understand and verify how outstanding balances are calculated.

**Expense Disputes and Manual Splitting**

Any member of a group, regardless of their role or financial involvement in an expense, may flag an expense if they believe that its information or calculations are incorrect. The relevant payer or payers are responsible for responding to the flagged expense. While an expense is under dispute, settlement of the entire expense is prevented until the disagreement is resolved. If a previously confirmed expense is disputed, its existing financial obligations remain unchanged until an approved correction is made. If members disagree with the application's expense-splitting calculations, a manual splitting option is provided, allowing members to directly specify their individual expense shares. The combined manually entered expense shares must equal the total expense amount and require approval from all financially affected members. If an agreement cannot be reached, the dispute remains unresolved.

**Trust Assumptions and Accepted Risks**

The application operates on the assumption that members within a group have an existing level of trust and are able to communicate with one another. Although a group member may intentionally misuse the expense flagging feature to delay or prevent settlement, this is an accepted limitation of the application. No additional flagging restrictions will be imposed on existing group members based on their financial involvement in an expense. However, individuals outside the group are strictly prohibited from viewing, flagging or modifying any of the group's expenses. Group members are responsible for resolving interpersonal conflicts and financial disagreements among themselves. The application's responsibility is to maintain accurate, consistent and transparent financial records, enforce access restrictions and prevent unauthorised manipulation of financial obligations, rather than determine which member is truthful or enforce real-world debt repayment.



## 5. Member Removal and Outstanding Debts

**Member Departure and Removal**

Members who have outstanding financial obligations, whether they owe money or are owed money, are not permitted to leave or be removed from a group. Having a zero net balance alone is insufficient to determine whether a member is eligible to leave, as they may still be involved in individual unsettled financial obligations. A member may only leave or be removed once all financial obligations involving them have been settled or confirmed debt simplification has eliminated their involvement in any remaining repayments. Members who are involved in pending expense creation, modification, deletion or repayment approval requests are also prohibited from leaving or being removed until these requests are resolved.

**Member Removal Authority**

Member removal and invitation permissions follow the Group Roles and Permissions established in Question 3. Only Group Leaders have the authority to invite or remove members, regardless of whether the group has outstanding debts. Being an expense payer does not automatically grant administrative privileges. Group Leaders cannot override the financial restrictions associated with member removal, even if they are owed money by the member. The same eligibility requirements apply to voluntary departure and removal by a Group Leader.

**Financial Integrity After Member Departure**

The departure of a member must not negatively affect the outstanding balances or financial records of the remaining members. All existing expenses, repayments and settlement records associated with the departing member must be preserved for historical reference. Expenses involving former members may only be modified or deleted if permitted under the existing approval mechanisms and if the changes do not affect the former members' financial positions. Former members cannot incur additional financial obligations after leaving the group. If a correction involving a former member is necessary, the remaining members may communicate with that individual outside the application or invite them back into the group before initiating the correction.

**Historical Access and Group Rejoining**

Former members retain read-only access to the group's historical expenses, repayments and settlement records as they existed up to the point of their departure. They cannot modify or flag expenses, manage group membership or access new expense records created after their departure. Former members may rejoin a group through an invitation from a Group Leader. Upon rejoining, they regain access to the group's historical records, including expenses recorded during their absence. However, rejoining a group does not automatically assign financial obligations from expenses recorded while they were absent.

**Account Deletion and Financial Record Retention**

As established in Question 2, all users must register an account, and guest mode is not supported. Financial records and group memberships are associated with a persistent user identity rather than directly with an email address. Changing an email address must not affect a user's existing financial obligations. Users with outstanding financial obligations or pending financial approval requests cannot delete their accounts through the ordinary account deletion process. Account deactivation may be permitted, provided that existing financial records, group memberships and outstanding obligations are preserved. Account deletion must not invalidate the financial records of other members, while the retention of personal information must comply with applicable privacy requirements. If a user registers a new account using a different email address, the original account's financial obligations remain recorded. Identifying whether multiple accounts belong to the same real-world individual is outside the current scope of the application.

**Debt Enforcement and Accepted Risks**

The application's responsibility is to maintain accurate, consistent and transparent financial records rather than enforce real-world debt repayments. If a member abandons their account, refuses to repay outstanding debts or ceases communication with other group members, their financial obligations remain recorded in the application. Other members cannot unilaterally remove these obligations or bypass the established approval mechanisms. The possibility of users abandoning their accounts, creating new accounts or refusing to repay their debts is an accepted limitation of the application. Group members are responsible for resolving such financial disagreements among themselves.




## 6. Settlement Responsibilities

**Repayment Roles and Responsibilities**

The application distinguishes between an expense payer, a repayment sender and a repayment recipient. An expense payer is a member who originally paid for an expense, while a repayment sender is a member transferring money to settle an outstanding financial obligation, and a repayment recipient is a member receiving the repayment. Due to debt simplification, the repayment recipient may not necessarily be the original expense payer. Either the repayment sender or recipient may initiate a repayment record, but both parties must confirm the repayment before it is considered successful. All actual monetary transfers take place outside the application, as the application is responsible only for calculating, recording and tracking financial obligations.

**Repayment Confirmation and Status**

Repayments are classified as pending, confirmed, rejected or cancelled. Pending repayments do not reduce actual outstanding balances until both parties have confirmed the repayment. However, the application may display pending repayment amounts and projected outstanding balances separately for users' reference. If a repayment is rejected, the original outstanding balance remains unchanged, and the rejected repayment record is retained for historical reference. The sender and recipient are responsible for communicating with one another to resolve any disagreements before submitting a corrected repayment record. To prevent duplicate repayments, if either party has already recorded a real-world transfer, the other party must confirm the existing repayment record rather than create a separate record for the same transfer.

**Repayment Modification and Cancellation**

Confirmed repayment records may be corrected or cancelled if both the repayment sender and recipient approve the proposed changes. Neither party may unilaterally modify a confirmed repayment amount. Until both parties approve the proposed correction or cancellation, the original confirmed repayment remains valid. Previous repayment records and their modification histories are retained for transparency and accountability. Correcting or cancelling a repayment record within the application does not reverse an actual monetary transfer made outside the application. Repayment corrections must also comply with the former-member restrictions established in Question 5, ensuring that former members cannot unexpectedly incur additional financial obligations after leaving a group.

**Partial Repayments and Debt Simplification**

Members may make partial or full repayments towards their outstanding financial obligations. Partial repayments reduce the relevant outstanding balance by the confirmed repayment amount, leaving the remaining amount as unsettled debt. The application supports both individual expense settlement and overall group-level settlement through debt simplification. Members may choose to settle a specific expense or repay their overall simplified financial obligations. When a group-level repayment is made, the application must account for the repayment against the underlying financial obligations to ensure that individual expense settlement statuses remain accurate. Simplified debts are recalculated only after a repayment or repayment correction has been confirmed. Expenses are labelled as unsettled, partially settled or fully settled, depending on their remaining financial obligations.

**Overpayments and Refunds**

If a member repays more than their outstanding financial obligation, the excess amount is recorded separately as a refund owed to that member. Refunds are displayed independently of ordinary outstanding debts and are excluded from the ordinary debt simplification process to avoid confusion. Both the refund sender and recipient must confirm that the refund has been made before the refund obligation is considered settled. Outstanding refunds are treated as unsettled financial obligations and therefore prevent affected members from leaving or being removed from the group. A group cannot be deleted while outstanding refunds remain.

**Financial Integrity and Application Responsibilities**

The application must maintain accurate and consistent financial records throughout the repayment lifecycle, including repayment creation, confirmation, rejection, modification, cancellation and refunds. Members involved in pending repayment or refund approval requests cannot leave or be removed from a group until the relevant requests are resolved. All confirmed repayments, rejected repayments, cancelled repayments, refunds and modification records are retained for historical tracking and accountability. The application operates on the assumption that members communicate with one another and truthfully confirm their financial transactions. The application is not responsible for processing monetary transfers, verifying external bank transactions, enforcing real-world repayments or resolving interpersonal financial disputes. These responsibilities remain with the respective members.




## 7. User Needs and User Stories

**Group management**

US-01 — Group creation

As a registered user, I want to create separate groups for different trips, events or activities, so that I can organise shared expenses without mixing unrelated financial records.

US-02 — Group membership management

As a Group Leader, I want to invite and remove eligible members and manage their roles, so that I can maintain control over group membership.


**Expense management**

US-03 — Expense creation

As an expense creator, I want to record an expense and identify its actual payers and participants, so that financial responsibilities are accurately assigned to the relevant members.

US-04 — Customised expense splitting

As an expense participant, I want to customise my expense share or exclude myself from an expense before confirmation, so that I am not charged for items or activities that I did not participate in.

US-05 — Expense confirmation

As an expense payer or participant, I want to review and approve my recorded payment amount or expense share, so that incorrect financial obligations are not recorded without my consent.

US-06 — Expense disputes and corrections

As a group member, I want to flag incorrect expenses and request appropriate corrections, so that financial discrepancies can be resolved before settlement.


**Financial tracking and settlement**

US-07 — Outstanding balances and debt simplification

As a group member, I want to view my original and simplified outstanding financial obligations, so that I can understand how much I owe or am owed while reducing unnecessary monetary transfers.

US-08 — Partial and full repayments

As a repayment sender, I want to record partial or full repayments made outside the application, so that I can keep track of my remaining outstanding debts.

US-09 — Repayment confirmation

As a repayment recipient, I want to review and confirm recorded repayments, so that outstanding balances are only reduced when both parties acknowledge the payment.

US-10 — Refund management

As a member who has overpaid, I want to track outstanding refunds separately from ordinary debts, so that I can clearly identify any excess payments that should be returned to me.


**Historical records and departure**

US-11 — Financial history

As a current or former group member, I want to access the historical expense, repayment and modification records that I am authorised to view, so that I can verify previous financial transactions and resolve discrepancies.

US-12 — Group departure

As a group member, I want to leave a group once all my financial obligations and pending requests have been resolved, so that I can stop participating without affecting the financial records of other members.


## 8. Roles and Permissions Matrix

The roles and permissions matrix is separated into four categories: Group Management, Expense Management, Repayment and Refund Management, and Account Management.

**Legend:**

- Y — Allowed
- N — Not allowed
- C — Allowed subject to conditions
- R — Can initiate a request, subject to approval
- — — Not applicable to this role

### 8.1 Group Management Permissions

| Action | Registered User (Outside Group) | Regular Member | Group Leader | Former Member |
| --- | :---: | :---: | :---: | :---: |
| Create group | Y | Y | Y | Y |
| Join group | C | — | — | C |
| Rename group | N | N | Y | N |
| Delete group | N | N | C | N |
| Invite members | N | N | Y | N |
| Remove members | N | N | C | N |
| Leave group | — | C | C | — |
| Promote member to Leader | N | N | Y | N |
| Demote Group Leader | N | N | C | N |
| Transfer leadership | N | N | Y | N |
| View group members | N | Y | Y | N |
| Rejoin group | — | — | — | C |
| View historical group records | N | Y | Y | C |

**Conditions:**

- Joining or rejoining a group requires an invitation from a Group Leader.
- Members cannot leave or be removed while they have outstanding financial obligations, refunds or pending financial approval requests.
- Having a zero net balance alone does not guarantee eligibility to leave.
- A group cannot be deleted while unsettled financial obligations remain.
- Demoting a Leader must not leave an active group without a Leader.
- If the last Leader leaves without appointing a successor, leadership is automatically reassigned to a remaining member, if one exists.
- Former members retain read-only access to historical records up to their departure.

### 8.2 Expense Management Permissions

| Action | Regular Member | Group Leader | Expense Creator | Expense Payer | Expense Participant | Former Member |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Create expense | C | C | — | — | — | N |
| View expense details | Y | Y | Y | Y | Y | C |
| View individual orders and prices | Y | Y | Y | Y | Y | C |
| View individual expense shares | Y | Y | Y | Y | Y | C |
| Select payers during creation | — | — | Y | — | — | N |
| Select participants during creation | — | — | Y | — | — | N |
| Confirm own payment amount | — | — | — | Y | — | N |
| Confirm own expense share | — | — | — | — | Y | N |
| Reject assigned expense share | — | — | — | — | Y | N |
| Exclude oneself before confirmation | C | C | C | C | Y | N |
| Customise own expense share before confirmation | C | C | C | C | Y | N |
| Request expense modification | N | R | R | — | — | N |
| Request expense deletion | N | R | R | — | — | N |
| Request modification of own expense share | C | C | C | C | R | N |
| Request correction of own payment amount | — | — | C | R | — | N |
| Approve financial modifications | C | C | C | C | C | N |
| Approve expense deletion | C | C | C | C | C | N |
| Flag expense | Y | Y | Y | Y | Y | N |
| Respond to flagged expense | — | — | — | Y | — | N |
| Cancel own pending request | C | C | C | C | C | N |
| Modify fully settled expense directly | N | N | N | N | N | N |
| Delete fully settled expense | N | N | N | N | N | N |
| View expense modification history | Y | Y | Y | Y | Y | C |

**Conditions:**

- Expense creators must belong to the group and be involved in the expense.
- Financial modifications and deletions require approval from all financially affected members.
- Group Leaders cannot bypass financial approval requirements.
- Only one pending modification or deletion request may exist per expense.
- Only the request initiator may cancel their pending request.
- Partially settled expenses may be modified or deleted through the approval process, provided previous repayments are accounted for.
- Late-joining members may view historical expenses but cannot modify expenses recorded before they joined.
- Late-joining members are considered current group members rather than former members.
- Any current group member can flag an expense, even if they did not participate in the expense.
- Fully settled expenses are read-only.
- Former members can only access authorised historical records.
- Individuals who have never belonged to the group cannot access its expense records.

### 8.3 Repayment and Refund Permissions

| Action | Regular Member | Group Leader | Repayment Sender | Repayment Recipient | Former Member |
| --- | :---: | :---: | :---: | :---: | :---: |
| View outstanding balances | Y | Y | Y | Y | C |
| View original financial obligations | Y | Y | Y | Y | C |
| View simplified debts | Y | Y | Y | Y | C |
| View repayment history | Y | Y | Y | Y | C |
| Initiate repayment record | — | — | Y | Y | N |
| Confirm repayment | — | — | Y | Y | N |
| Reject repayment | — | — | Y | Y | N |
| Record partial repayment | — | — | Y | Y | N |
| Record full repayment | — | — | Y | Y | N |
| Settle individual expense | — | — | C | C | N |
| Settle overall simplified debt | — | — | C | C | N |
| Request repayment correction | — | — | R | R | N |
| Approve repayment correction | — | — | Y | Y | N |
| Request repayment cancellation | — | — | R | R | N |
| Approve repayment cancellation | — | — | Y | Y | N |
| View refund records | Y | Y | Y | Y | C |

**Conditions:**

- Both the repayment sender and recipient must confirm a repayment.
- Pending, rejected and cancelled repayments do not reduce outstanding debts.
- The same real-world transfer must not be recorded as multiple repayments.
- Confirmed repayments can only be corrected or cancelled with mutual approval.
- Settlement of disputed expenses is prohibited until the dispute is resolved.
- Refunds are displayed separately from ordinary debts.
- Refund settlement requires confirmation from both the refund sender and recipient.
- Group Leaders have no additional authority over another member's repayment.
- Former members may only view historical financial records up to their departure.

### 8.4 Account Management Permissions

| Action | Registered User |
| --- | :---: |
| Manage own account | Y |
| Change email address | Y |
| Deactivate own account | C |
| Delete own account | C |
| Delete another user's account | N |
| Delete own outstanding financial obligations directly | N |
| Access unauthorised group records | N |

**Conditions:**

- Ordinary account deletion is prohibited while the user has outstanding financial obligations or pending financial approval requests.
- Account deactivation must preserve financial records and outstanding obligations.
- Changing an email address must not affect financial records.
- Creating a new account does not eliminate obligations associated with the original account.
- Financial record retention is subject to applicable privacy requirements.

### 8.5 Role Relationships

The roles defined in the permissions matrices are not mutually exclusive. A registered user may be a Regular Member or Group Leader within a group while simultaneously holding different expense-specific and repayment-specific roles.

Group roles determine administrative permissions, while expense and repayment roles determine financial responsibilities within specific records.

A permission marked as not applicable (—) does not necessarily prohibit the user from performing that action. The user may obtain the relevant permission through another applicable role, subject to the established business rules.

Administrative privileges do not override financial approval requirements or financial integrity restrictions.

Permissions are evaluated in the context of the relevant group, expense or repayment record. All applicable membership, historical access and financial restrictions take precedence over permissions granted by individual roles.
