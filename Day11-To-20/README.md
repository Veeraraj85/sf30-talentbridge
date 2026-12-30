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
- 150 records insertion and Tried with SOQL 101 Error and corrected the code.<br>
<br><b> Q: Rewrite the bad code a second way: collect the candidate Ids in a Set, run one query into a Map<Id, Candidate__c>, then loop. When would you need this SET + MAP version instead of the relationship query?</b><br>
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
**Trigger Events and action:**
<img width="1158" height="826" alt="image" src="https://github.com/user-attachments/assets/0525487c-3d7b-4bf7-8358-5728b978ed6d" />
Trigger Event: Determines when the trigger executes.
Trigger Action: Determines what your Apex code does when the trigger executes.<br>
 ## BEFORE Trigger
Executes before the record is saved to the database.
Typically used to validate or modify the record being saved.
You can directly modify fields using Trigger.new without an additional DML statement.<br>
 ## AFTER Trigger
Executes after the record has been saved, but before the transaction commits.
Typically used when you need the saved record's ID or want to create/update related records.
Records in Trigger.new are read-only in after triggers.
NOTE: 
✅ Insert supports Before and After.
✅ Update supports Before and After.
✅ Delete supports Before and After.
✅ Undelete supports After only.

<b> Q: Can we write multiple Triggers on an Object?</b>
Ans: Salesforce allows multiple triggers on the same object. However, when multiple triggers exist for the same object and event, Salesforce does not guarantee their execution order.You cannot rely on which trigger executes first.
Therefore, a common Salesforce best practice is One Trigger Per Object + One Handler Framework which helps developers control the sequence of business operations.

<b> Q: Why no Before Undelete?</b>
Ans: Salesforce only provides after undelete because the record is restored before the undelete trigger executes.

<b> Q: Why does the trigger hold no logic itself, only calls to the handlerclass?</b>
Ans:Salesforce does not prohibit writing business logic directly inside a trigger. Using a handler class is a software design best practice. The trigger and handler execute within the same transaction.
In a Trigger Handler Framework, we typically keep the trigger lightweight and move the business logic into a separate Apex handler class due to 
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

---
## Day 13:TEST Classes
An Apex Test Class is used to verify that Apex code works correctly, produces expected results, and doesn't break existing functionality when changes are introduced.<br>
Apex Test Classes are not just for achieving 75% code coverage. Their primary purpose is to validate business logic, prevent regression issues, and ensure reliable Salesforce deployments.<br>
1. Validate Apex Code<br>
. Verify that Apex classes, triggers, and methods work as expected.<br>
. Check whether business logic produces correct results.<br>
. Identify errors before deploying code to production.<br>
2. Meet Salesforce Code Coverage Requirements<br>
. Salesforce requires at least 75% overall Apex code coverage for production deployments.<br>
. All Apex triggers must have some test coverage.<br>
. Test classes help meet these requirements by executing Apex code during testing.<br>
Important: 75% coverage alone doesn't guarantee that the code works correctly.<br>
3. Prevent Regression Issues<br>
. Ensure new code changes don't break existing functionality.<br>
. Detect unexpected behavior after modifying Apex classes or triggers.<br>
. Support safer Salesforce releases.<br>
4. Test Positive and Negative Scenarios<br>
. Positive Testing: Verify that code works with valid inputs.<br>
. Negative Testing: Verify that code handles invalid inputs correctly.<br>
. Bulk Testing: Verify that code handles multiple records efficiently.<br>
5. Test Without Affecting Actual Data<br>
. Test classes generally create their own test records.<br>
. Salesforce rolls back test data changes after execution.<br>
. This prevents test execution from permanently modifying business records.<br>
6. Validate Governor Limit Handling<br>
. Test classes help identify issues related to Salesforce governor limits.<br>
. Test.startTest() and Test.stopTest() provide a separate set of governor limits for the code being tested.<br>
. Help verify bulk-processing behavior.<br>

*Key Apex Test Class Components*

<img width="556" height="212" alt="image" src="https://github.com/user-attachments/assets/746e47a0-e492-4de2-84ab-879af3a7391f" />

---
## Day 14:Apex code to handle single record and Bulkification.
Simplified SOQL query and DML operation in Apex - Not recommended.
<img width="1243" height="290" alt="image" src="https://github.com/user-attachments/assets/6951e6d3-f45c-47d4-8662-69c40fff80ba" />
The above code does not work in bulk jobs, Rather it would fail.
To make the code work efficiently efficiently in a single transaction by using collections, minimizing SOQL queries, and performing DML operations outside loops, we follow Bulkification as below.
<img width="1248" height="260" alt="image" src="https://github.com/user-attachments/assets/64c81ca3-3666-4b19-94e5-fcaa19eeeaff" />
<br>
1.Apex Bulkification	-> Writing Apex code to efficiently process multiple records in a single transaction.<br>
2.Bulk-Safe Trigger	-> A trigger designed to handle multiple records without exceeding governor limits.<br>
3.Governor Limit Optimization	-> Reducing SOQL queries and DML operations to stay within Salesforce limits.<br>
4.SOQL/DML Outside Loops	-> A key bulkification best practice.<br>
5.Bulk Testing	-> Testing Apex with large record batches, typically 200 records.<br>
6.Apex Trigger Refactoring	-> Improving existing trigger code to make it efficient and maintainable.<br>

<b>Q: What is Apex Bulkification?</b><br>
Ans: Apex Bulkification is the practice of designing Apex code to process multiple Salesforce records efficiently in a single transaction by using collections, minimizing SOQL queries, and performing DML operations outside loops.

---
## Day 15: Apex Managed Sharing | Salesforce Record-Level Security
Based on how the OWD (Organization-Wide Defaults) is set for each object record level Access(Private/Public Read/Write/Public Read Only/	Public Full Access/Public Read/Write/Transfer/Controlled by Parent) under the Sharing Setting, SF sets the level of visibility and usage of the records of those objects.<br>
Further Records can be shared manually/automation process with Apex class by setting the 'Apex Sharing Reason'.<br>
<ins>Organization-Wide Defaults (OWD)</ins>
- OWD defines the baseline record access for users.
- Setting OWD to Private restricts access to records unless access is granted through ownership, role hierarchy, or sharing mechanisms.
- Configured Job_Opening__c with Private access.
- Application__c inherits sharing from its parent through Controlled by Parent
<ins>Apex Managed Sharing</ins>
Apex Managed Sharing provides programmatic record-level access when standard sharing rules cannot meet complex business requirements
## Lesson learned
- Job_Opening__Share: Sharing object for Job Opening records.
- ParentId: ID of the Job Opening being shared.
- UserOrGroupId: User or group receiving access.
- AccessLevel: Permission granted, such as Read or Edit.
- RowCause: Identifies the reason for sharing.
- Apex Sharing Reason: Identifies why access was granted,Supports programmatic sharing,Preserves Apex-managed sharing records during ownership changes.
- sharing records using Job_Opening__Share.
- Insert sharing records using Database.insert(shares, false).
-  <b>With sharing: Enforces record-level sharing rules for the running user.</b>
-  <b>Without sharing: Executes without enforcing record-level sharing rules.</b>
-  <b>Inherited sharing: Inherits the sharing context of the calling code, with defined behavior for entry points.</b>
---
## Day 16:Excecption Handling with Error Log
<ins> Exception Handling</ins>: 
Exception handling is a mechanism used to identify and manage errors that occur during Apex execution.<br>
Instead of allowing an unexpected error to interrupt execution without technical explanation to user, we can catch the exception and take appropriate action and send clear message why it failed in busines/application aspect to the user.<br>
We can maintain a custom object say Error Log to catch the red technical error with <b>try-Catch-Finally </b>Blocks in the code.
<br>
1. try Block
- Contains code that might throw an exception.
- If an exception occurs, execution transfers to a matching catch block.
2. catch Block
- Handles exceptions thrown inside the try block.
- Helps developers identify and troubleshoot errors.
- Multiple catch blocks can handle different exception types.
3. finally Block
- Executes after the try/catch processing.
- Runs whether an exception occurs or not.
- Useful for common cleanup operations.
<b>Common Apex Exceptions:</b>
<img width="547" height="203" alt="image" src="https://github.com/user-attachments/assets/bac0213c-8a75-435d-b4c2-114708f096d6" />

<ins>Important Apex Methods</ins>
- getMessage(): Returns the exception message.
- getTypeName(): Returns the exception type.
- getLineNumber(): Returns the line where the exception occurred.
- getStackTraceString(): Returns the exception stack trace.
Followed Apex Exception handling architecure with
- ApplicationException (Apex class)
- Logger (Apex class)
 - StageService (Apex class)
- Error_Log__c (Custom Object)
<br>
Refer: 
https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZloLN
<br>
https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZloOb
<br>
https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZloMz
<br>
<b>Q:Why is Logger declared without sharing? And why does the log survive here, when it would not if the exception were thrown again after logging? Two lines.?</b><br>
Ans: 
1. without sharing allows Logger to bypass record-level sharing rules, helping it create error logs regardless of the calling user's record access. It does not bypass CRUD/FLS automatically.<br>
2. The log survives because the exception is handled and the transaction completes successfully. If the exception is rethrown and remains unhandled, Salesforce rolls back the entire transaction, including the inserted Error_Log__c record.

---
## Day 17: Client updating the settings (Custom metadata)
Custom metadata types enable you to create your own setup objects whose records are metadata rather than data. These are typically used to define application configurations that need to be migrated from one environment to another, or packaged and installed.
Example case: When a client wants to limit how many active applications one candidate can have and not sure the right number.
Number can be changed dynamically as per the need. Most of the case if the Number is declared in scratch of the application, every time client needs to depend on developer to update but the client wants to feed by themself when needed.
Custom metadata API Name will be meta_data_Name__mdt
Unlike hardcoded values, Custom Metadata allows administrators to modify configuration records without changing Apex code.
Instead of modifying Apex whenever a business rule changes, we can maintain configurable values through Custom Metadata records
Custom Metadata Types (__mdt) stand distinction (Apart from org data) because their records are treated as deployable metadata, Not as org data.
<ins> Use Cases:</ins>
<br>
1. Business Rule Configuration: Maintain thresholds, limits, or business-specific settings.
2. Feature Toggles: Enable or disable application features through configuration.
3. Dynamic Record Processing: Determine how records should be processed based on configured values.
4. Environment-Specific Settings: Maintain different configurations across environments.
5. Reusable Apex Logic: Allow the same Apex implementation to work with different configuration values.
<br>
<ins>How Custom Metadata Works</ins>
1. Create a Custom Metadata Type.<br>
2. Define fields to store configuration values.<br>
3. Create Custom Metadata records.<br>
4. Retrieve configuration values using Apex.<br>
5. Apply those values dynamically in business logic.<br>
6. Modify configuration records when business requirements change, without updating Apex code.<br>
<b>Noted Points</b><br>
- Custom Metadata is configuration-driven, but not necessarily client-editable at runtime.
- Administrators can update configuration records through Salesforce Setup.
- Apex can read those values dynamically.
- Standard Apex DML cannot directly insert or update Custom Metadata records.
- Updating Custom Metadata does not automatically mean every end user can modify the configuration.
<br>
Reference: https://iqvia119-dev-ed.trailblaze.my.salesforce.com/setup/build/viewApexClass.apexp?id=01pNS00000ZkQTB
<br>
limitActiveApplications(List<Application__c> incoming) method invoked by ApplicationTrigger.

<b>Q: Why is the Default record a better place for this number than a Custom Setting or a constant in the class?
Hint: think about deployments from a test org to production.</b>
<br>
Ans: Default record in Custom Metadata Type (CMDT) is a better choice primarily because both the configuration and its value can be deployed together from a sandbox to production.
Custom Metadata Types support configuration-driven development. Unlike Custom Settings, whose records generally require separate migration, Custom Metadata records can be deployed alongside application metadata. Unlike Apex constants, their values can be changed without modifying or redeploying Apex code.

---
## Day 18: Asynchronous Processing using Queueable Apex
in Salesforce Execution can be categorized into 2 types 1) Synchronous execution and 2) ASynchronous execution.<br>
Normally, when you execute Apex code, Salesforce processes it synchronously.<br>
<ins>Synchronous execution:</ins>
- You execute Apex.<br>
- Salesforce processes the code immediately.<br>
- The calling process waits for execution to finish.<br>
<ins>Asynchronous execution using Queueable interface / Batchable interface:</ins>
- You submit a job to Salesforce.<br>
- Salesforce places the job in a queue.<br>
- Salesforce executes the job asynchronously when processing resources are available.<br>
- The original transaction doesn't need to wait for the job to finish.<br>
- Asynchronous execution can be done by implementing Queueable / Batchable interface.<br>
NOTE: Queueable Apex is not automatically faster. Its primary advantage is moving work into a separate asynchronous transaction with its own governor limits.<br>
<ins>Queueable Apex class structure:</ins>
<br>
<img width="589" height="194" alt="image" src="https://github.com/user-attachments/assets/76efec3e-8e3a-4616-902a-a89446c0ac1c" />
<br>
TestQ Queueable class implements 2 interfaces Queueable, Finalizer.<br>
Queueable - Enables asynchronous Queueable execution.<br>
Finalizer - Enables a callback after the Queueable job finishes.<br>
<br>
An interface defines methods that the implementing class must provide and define.<br>
This class implements both interfaces, so it must provide their respective execute() methods.<br>
 - QueueableContext: Provides information about the Queueable execution, including its job ID.<br>
 - context: Variable holding that information.<br>
 - System.attachFinalizer(this) -> "After this Queueable job completes, execute the Finalizer associated with this object."<br>
      . System.attachFinalizer() registers the Finalizer.<br>
      . this refers to the current object instance.<br>
 - "execute(QueueableContext context)" executes FIRST<br>
 - "execute(FinalizerContext context)" executes after the parent Queueable job finishes.<br>

Reference: https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZnOUrYAN
<br>
https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01qNS00000gbzKT
<br>
<img width="952" height="281" alt="image" src="https://github.com/user-attachments/assets/990a3d6f-2893-4493-9ed2-f4a8032bf49f" />

<b>Q:Why does the trigger run only after insert, not after update? </b>
Ans: 
<img width="622" height="74" alt="image" src="https://github.com/user-attachments/assets/fc550e50-aa5b-4b6d-a68a-410e68beaec9" />
In the above trigger only after insert scenario works because no after update mentioned.
Because it initiates candidate scoring when a new Candidate is created while avoiding repeated Queueable submissions caused by the Queueable's own update operation.

<b>Q:What would happen if the job’s own update people fired the trigger again? </b>
Ans: The trigger could enqueue another Queueable, creating recursive asynchronous execution. We prevent this by checking whether scoring-related fields actually changed before enqueueing another job.
<b>Q:Write a test that proves the score: enqueue between Test.startTest() and Test.stopTest().</b><br>
<b>Why use Test.startTest() and Test.stopTest()?</b><br>
Ans: 
They allow us to test asynchronous Apex execution. Queueable jobs submitted between these methods are executed synchronously for testing when Test.stopTest() is called, enabling assertions against the updated Candidate records.
<br>
---
## Day 19: Asynchronous Processing using Batchable and schedulable interface.
To process large volume of records asynchronously SF provides Batch Apex class<br>
To process an Apex class at a specific time SF provides Scheduled Apex class<br>
<b>Batch Apex</b> is an asynchronous processing mechanism used to handle large volumes of Salesforce records without processing everything in a single transaction.
Key Points:
Implements the Database.Batchable<SObject> interface.
Processes records in smaller groups called batches.
Each batch executes as a separate transaction with its own governor limits.
The default batch size is 200 records.
A batch query can retrieve up to 50 million records using Database.QueryLocator.
Batch Apex Methods
start()	-> Identifies records to process
execute()	-> Processes each batch of records
finish()	-> Executes after all batches complete
Batch Apex Syntax:
<img width="623" height="237" alt="image" src="https://github.com/user-attachments/assets/9010bbc1-99ed-46bd-924b-256c73c09c0c" />

How to execute Batch Apex:<br>
Database.executeBatch(new CandidateBatch(), 200);

<b>Scheduled Apex</b> allows Salesforce to execute Apex classes automatically at specified dates and times.
Key Points:
Implements the Schedulable interface.
Uses the execute(SchedulableContext sc) method.
Can schedule Batch Apex execution.
Uses a CRON expression to define the execution schedule.
Schedule Apex Syntax:
<img width="443" height="87" alt="image" src="https://github.com/user-attachments/assets/b1caae10-e475-43aa-a87d-bf2a9fee48c7" />

How to execute Schedule Apex:<br>
String cronExp = '0 0 2 * * ?';
System.schedule('Daily Candidate Batch', cronExp,  new CandidateBatchScheduler());

<img width="470" height="256" alt="image" src="https://github.com/user-attachments/assets/41f6c1c2-e6ed-4c12-8a03-5df094d9c54f" />

Comparision of Batch, Schedule, Queueuable<br>
<img width="648" height="275" alt="image" src="https://github.com/user-attachments/assets/4460cef8-9f9e-4936-879c-b8069ba24286" />

Quick Understanding
Batch Apex: Use when processing thousands or millions of Salesforce records.
Scheduled Apex: Use when Apex needs to run automatically at a specific time.
Queueable Apex: Use for asynchronous processing that doesn't require splitting a large dataset into batches.
Scheduled Apex controls when code runs, while Batch Apex and Queueable Apex primarily control how work is processed.

Important Governor Limits
Batch Apex supports up to 50 million records through Database.QueryLocator.
Maximum batch size is 2,000 records.
Default batch size is 200 records.
Up to 5 batch jobs can be queued or actively processing concurrently.
Scheduled Apex supports up to 100 scheduled Apex jobs at a time.
In Day 19 task Is_Stale__C field checkbox field on Application object will be updated to true once the Batch Apex is run at the specified time of scheduler class/










