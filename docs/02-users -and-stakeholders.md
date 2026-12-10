# Users and Stakeholders

## 1. Stakeholder Identification

Developers/System Administrator, Users such as students, friends, etc


## 2. User Accounts and Registration

There should be two options for user accounts. The first option should be a guest mode. This feature is for simpilcity and ease for users who do not want to create an account just to use this application. This mode should be compatible with users with authorized accounts. However, they will get limited features (ie, they cannot be part of maybe a selected number of groups, or be added in too many expense, else if may seem like a bot). Second option will be authorized user. In this case, they are given more features, ie they can be added to more groups/expenses. In both cases, registered users and guest mode should be able to self-record expenses themselves. If one decides to register later, we can just extend the features to the authorized account. Registration at this stage should not be compulsory because this is just a simple expense tracker. When we deal with more complicated stuff later like adding payment gateways, linking to bank accounts, then we will users to undergo proper registration. 

Limited features:
Cannot be added to a max number of groups?
Cap expense, like cannot set amount to a certain limit?


## 3. Group Ownership and Management

Every member of the group needs to be given equal responsibilites (meaning anyone should be given equal rights to create groups, edit group name, create expense, remove expense, exit/leave group etc). Howvever, certain conditions apply for some responsibliltes. For example, to exit group, users must have settled every bill before given the option to leave. 


## 4. Expense Ownership and Responsibilities

Consider the dinner example from Section 4, where Alice records the expense but Bob actually pays for it. In this case, there should be an option to indicate which member/s in the group has actually paid the meal. This is to differentiate between the one who created the expense/group (this can be anyone), vs who actually paid for the meal. This option should allow the option of a single person of multiple users to split the bill first (ie, if just Alice paid the bill for 5 friends, or Alice and Bob paying for 5 friends). Someone who is not part of the expense should not be able to view the details as it invasion of privacy. (This goes back to the point, if a user joins the group late, he should be able to see). If any member of the group disagrees with the amount assigned, maybe we can set the an option for a member to flag so that the payer can confirm. However, the member should not be able to adjust the price because it defeats the purpose if he can just set to a lower amount that he owes.


## 5. Member Removal and Outstanding Debts

Going back to the point above, if any member has unsettled debts, they WILL not be given the option to leave the group. This is because this defeats the purpose this app if anyone can come and go without settling the bill. So no matter what he does, he will still have that expense recorded and he will still remain in the group. (If let say he is in guest mode, unfortunately I dont see how we can help as he developer, because i dont plan to store records from guest mode. In authorized user mode, we can recover the same account if the user deletes to try to trick the system into forgetting the expense, ie the expense stays tied to his registered account). At a clean slate (ie when no one owes anything yet), all members in a group are allowed to add/remove members. However, when there is settlements, I think that it makes sense if only the people who paid the bill (see option above where users select who pays bill to differentiate who creates expense) should be allowed to remove another member.


## 6. Settlement Responsibilities

Application should consider the debt settled whenever the payer confirms payment is recieved. Once payer confirms, debt is considered settled. In the case where the member accidentally enters wrong amount, and amount is less than repayment debt, payer should have the option to edit how much the member has actually repaid, leaving the remaining balance as unsettled debt. In the case where member accidentally pays more, maybe we can add like a refund tab or option?


## 7. User Needs and User Stories

As a user, I want the app to split the expenses accurately and fairly, so that I can save trouble and time from manually calculating myself.

As a member, I want the app to be simple to use, and displays information correctly, accurately and does not give irrelavent info, so that it is easy to use.

As a payer, I want the app to ensure that the is measures in place so that members do not find loopholes to circumvent the splitting process (such as deleting an account to remove expense, removing themselves from group with unpaid debt, editing owed repayments to make it lesser), so that it is efficient and accurate.

As a developer, I want people who use the application to find the steps that prompts information makes sense, so that it can allow the ease of use for new users

As a developer, I want to ensure that that is sufficent control given to each member in a group, so that the application remains feasible to use without it being overly restrictive.


## Performance Matrix

