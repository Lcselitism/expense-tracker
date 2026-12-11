### 1) Why Expense Tracker Project? What makes you interested in it.

I am interested in this because my friends and I are going on our graduation trip, and I want to learn how to build my own expense tracker so that I can learn how to build a full-stack project, as well as fine-tune the front-end design of the application such that it is more visually appealing to my liking. 


### 2) What specific real-world scenario would your application address?

This application should help users who want to travel in groups where different people would pay for different things. This application should make it easier for them to split the bill instead of manually calculating every single transaction where the particular user owes someone, or someone else owes the user. 


### 3) How do people currently handle this problem without your application?

Currently, our friend group manually calculates and list who pays for the certain items, and we divide it. If the meal is uneven, we calculate individually how much our meal cost, add service tax and gst and split the bill


### 4) What are the three biggest problems with their current approach?

It is very tedious because if different people pay for each other on different occassion, it can be hard to keep track of who owes who and who needs to pay. Also, this causes many unneccessary intermediatery transactions.


### 5) What should be improved for these people after your application is introduced?

It should simplify the process, making it more fuss-free and time-efficient and reduce human errors such as miscounting the amounts owed


### 6) Existing solutions

We have not used existing solutins yet. The main goal for this project at this stage is to learn full stack development, so the product may be same as existing solutions. However, when the baseline is done, we can start to add extra features as mentioned, such as camera to scan receipts, link payment applications, or others (maybe will think of other ideas, or prompt some new ideas)


### 7) Intended usage

The intended usage for this application should work for anyone that is using this application. My plan is that any user can create an "expense" such as like dinner or like lunch, etc, and add group members that are part of this group. Each "expense" application should be done indivdaully, but needs to be stored until the person that owes money has returned the money. Ie, we can have multple of such expenses: "lunch", "snack break", "coffee", etc, any anyone can create it. If the splitting is done immediately, we can close the "expense", else it woul=d be tracked.


### 8) Currency

For currency, right now I would like to focus on SGD (singapore dollar) and Jpy (japanese yen). Will include other currencies in the future if possible. 


### 9) Definition of settlement

Right now my goal is just to make it an expense tracking application, so it should just display how much each person owns, records the repayments, track outstanding balance, and make it easy to use. For payment processing application, i will do it in the future, but not right now as it is quite complex for me now and I lack time.


### 10) Constraints and assumptions

The constraints are that I am trying to finish this project by end of January. This can be done with internet access and people are trusted to record their expense accurately. (of course we can upgrade this in the future where we can add taking picture of reciept so we can skip even the manual recording of bill). For GST and service tax as I mentioned, it should be divided equally by number of people, not by the cost of each persons order.

### 11) Success criteria

The application should describe the total paid amount, and the user should have the option of whether they want to split the bill equally, or to manually edit the cost of each individual item that a particular person has ordered. The application also needs to minimize unnecessary transactions, ie make the least number of users included within a bill to transfer money to each other and also ensure that the application calculate expenses correctly and outstanding amounts are tracked accurately. If there are decimal places, we should average it such that every person pays equally. 



### 12) Group and expense organisation

Should users create a persistent group, such as "Japan Graduation Trip", and record multiple expenses within that group? Or should every expense be independent, with its own participants? Would I want to support both approaches? Why?

Answer: At this stage, I would rather a persistent group, so that this does not mix transactions from outside of this "japan trip".  Of course, if there is time in the future, we can support both options.


### 13) Settlement behaviour

Should users settle individual expenses, settle their accumulated balances across multiple expenses, or both?
Should partial repayments be supported? Should settled expenses remain in the expense history?

Answer: Both. I think for repayment it should  make sense to let the user decide if we wants to wait for the end of the day to settle (ie settle across multiple expense) or settle it immediately. This is unavoidable because i think that if we limit to just one way to settle, this application will be pointless. Partial repayments can be supported as well, this will be just be deducted or added to the total tracked amount per user. Settled expenses should remain in the histroy as a log that repayment is made. 


### 14) Multiple currency handling

Should SGD and JPY balances be tracked separately, or should expenses be converted into a common settlement currency? If conversion is supported, when should the exchange rate be determined?

Answer: Tracked seperately, ie give both currency options, in sgd and jpy and use a fixed ( we will use exchange rate of the day we fly) conversion rate first. For using a fluctuating exchange rate, maybe we do that some other time, as an improvement)


### 15) Rounding and financial correctness

How should the application handle an expense of SGD 100 split equally among three people? How should it handle JPY 1,000 split equally among three people? Is ensuring that the individual shares sum exactly to the total expense more important than ensuring identical shares?

Answer: We should try to split the amount as evenly as possible. If the amount is impossible to divide, ie 100/3 = 33.333, assign the last 0.01 to a randomly selected user. (must be random). We need the individual amount to sum to the total amount. This should be tied to a user for one transaction, ie, after refresh, that remaining 0.01 should be with the same person, unless it is a different transaction.  


### 16) Definition of success

What is the minimum complete experience that my friends should be able to accomplish using the application during our graduation trip? How would I demonstrate that the application is easier to use and more accurate than our existing manual approach?

Answer: Any user should be able to create an expense, within each expense, the user who creates can add members involved in that expense. The expense should track the total amount of money, and divide it in such as way that it is as even amount as possible. Any remianing amount that cannot be divided should be split among the maximum number of people such that everybody pays close to each other (this is for equal splitting option), other option is to manually choose which dish each person ate and manually add that in the tracker within the expense. Amount owed should be shown to all users in both japanese yen and sgd, using a fixed exchange rate and repaid amounts should be stored as a history log. Users should also be given the option to settle at any time, ie (they can chose to settle immediately, or combine expenses throughtout the day, multple days, or partial repayment). Of course, to test whether the method is working correct, we have to test using a trial run, where a group of friends are involved in a bill, where there are two cases, one is if we split the bill evenly (easy case), the other is if some people order more expensive dishes, or like add drinks etc, whether our app can handle the calculations correctly when we manually add the dishes per individual. 
