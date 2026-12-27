sf30-talentbridge for 30 Days Challenge.
----
## Day 11-To-20 Covered:
- Governor Limits and Bulkification
- Trigger and Trigger Handler Framework
----
## Day 11:Governor Limits & Bulkification
- Learnt Best practice how to make bulification without placing SOQL & DML operations within For Loops.
- Why SOQL and DML should be kept outside loops.
- Important Governor Limits
- How to write bulkified Apex code.
- How to monitor governor limits using the Limits class.
- 150 records insertion and Tried with SOQL 101 Error and corrected the code.
## Q: Rewrite the bad code a second way: collect the candidate Ids in a Set, run one query into a Map<Id, Candidate__c>, then loop. When would you need this SET + MAP version instead of the relationship query?
Ans: Refer: https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZlFc9
Use a relationship query when you simply need to retrieve fields from related records.
Use Set + Map when you need to:
 - Collect unique parent record IDs.
 - Retrieve and organize parent records separately.
 - Access parent records repeatedly using their IDs.
 - Process or update parent records independently.
 - Reuse the same Map across multiple loops.
Relationship Query = Retrieve related information.
Set + Map = Organize and process related records efficiently.

---
## Day 12:Trigger and TriggerHandlerClass.
Trigger Events and action:
<img width="1158" height="826" alt="image" src="https://github.com/user-attachments/assets/0525487c-3d7b-4bf7-8358-5728b978ed6d" />
Trigger Event: Determines when the trigger executes.
Trigger Action: Determines what your Apex code does when the trigger executes.
  ##BEFORE Trigger
Executes before the record is saved to the database.
Typically used to validate or modify the record being saved.
You can directly modify fields using Trigger.new without an additional DML statement.
  ##AFTER Trigger
Executes after the record has been saved, but before the transaction commits.
Typically used when you need the saved record's ID or want to create/update related records.
Records in Trigger.new are read-only in after triggers.
NOTE: 
✅ Insert supports Before and After.
✅ Update supports Before and After.
✅ Delete supports Before and After.
✅ Undelete supports After only.
## Q: Can we write multiple Triggers on an Object?
Ans: Salesforce allows multiple triggers on the same object. However, when multiple triggers exist for the same object and event, Salesforce does not guarantee their execution order.You cannot rely on which trigger executes first.
Therefore, a common Salesforce best practice is One Trigger Per Object + One Handler Framework which helps developers control the sequence of business operations.
## Q: Why no Before Undelete?
Ans: Salesforce only provides after undelete because the record is restored before the undelete trigger executes
## Q: Why does the trigger hold no logic itself, only calls to the handlerclass?
Ans:Salesforce does not prohibit writing business logic directly inside a trigger. Using a handler class is a software design best practice. The trigger and handler execute within the same transaction.
In a Trigger Handler Framework, we typically keep the trigger lightweight and move the business logic into a separate Apex handler class due to 
Reason	Explanation
1. Separation of Concerns	- Trigger identifies WHEN to execute; handler determines WHAT to execute.
2. Code Reusability	- Handler methods can be called from other Apex classes, Batch Apex, or other processes when appropriately designed.
3. Easier Maintenance	- Business logic changes can be made in the handler without modifying the trigger.
4. Easier Unit Testing	- Handler methods can be tested independently, although trigger tests are still necessary.
5. Better Readability	- The trigger remains short and easy to understand.
6. Scalability	 - Multiple business requirements can be organized into separate handler methods.
7. Recursion Control	- A handler framework can centrally manage repeated execution and prevent unwanted recursion.
8. Bulk Processing	- Handlers can organize bulk-safe logic for processing multiple records efficiently.

<ins>Three principles to remember on Triggers:</ins>
1. Trigger -> WHEN should the logic execute?
2. Handler Class -> WHAT business logic should execute?
3. Service Class (Optional) -> HOW should reusable business operations be performed?
