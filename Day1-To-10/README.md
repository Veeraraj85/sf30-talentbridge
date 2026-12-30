sf30-talentbridge for 30 Days Challenge. Need to add a line every day, and real code.
## Day 1-To-10 Covered:
- Account , Custom Object creation.
- Object Relationship, Validation Rules, Formulas.
- Profiles, Permission Sets, FLS, Flows.
- Apex/Anonymous code, Handle Duplicate Candidates - Apex with Collections.
- Queries and Query Categories and UPSERT with External ID field and Ternary Operator
----
## Day 1: Salesforce Account Creation
Created Salesforce account and created 2 Accounts named 'Nimbus Software' and 'Orbit Fintech' 
# Lesson learned: 
- Creating Account records with Phone number and websites
- Data storage of the org can be found from Setup->Storage Usage.
  . Data Storage: 5 MB
  . File Storage: 20 MB
  . Big Object Storage: 10,00,000 <br>
<b> Q: Why might a recruitment agency care about storage?</b><br>
Ans: A recruitment agency needs to manage storage because it handles large volumes of candidate records, resumes, job applications, and supporting documents. Proper storage management helps avoid Salesforce storage limits, control costs, and maintain efficient recruitment operations.
-----
## Day 2: Custom Object Creation
  Created a Custom Object 'Job_Opening__c'
  # Fields Created
  -Client (Lookup to Account)
  - Status (Picklist)
  - Min Experience (Number)
  # Lessons Learned
  - Created three Job Opening records.
  - Created the "Open Jobs" list view.
  - Understood the purpose of Allow Activities.
    <br>
<b> Q: Why did we tick Allow Activities?</b>
Ans: It is to allow users to create and track Tasks, Events and Activity History associated with individual Job Opening records which helps recruiters manage their daily activities, such as following up with hiring managers, scheduling meetings, and tracking recruitment-related tasks.
By enabling this feature, we can maintain a history of activities associated with each Job Opening.
----
## Day 3: Object Relationships
  Created 2 new custom objects 
  - Candidate
  - Application
  # Lessons Learned
  - Application objects acts as a Junction object between 'Job Opening' and 'Candidate' 
  - A Rollup summary Field 'Applicant Count' created that counts the number of Applications.
  - Understanding relationships between Job Opening and Candidate.
  <img width="1128" height="665" alt="image" src="https://github.com/user-attachments/assets/0a753b1e-8831-4fbf-98c9-90ffed4b7e1f" />

 <br>
<b> Q: Why can't we create a Roll-Up Summary field on Account to count its Job Openings?</b><br>
Ans: Salesforce supports native Roll-Up Summary fields when the parent and child objects have a Master-Detail relationship.
But Job openings has only a Lookup field 'Client' to Account by which SF doesnt allows to roll up summary logically.
Where as object Application has a Master Detail relationship fields 'Candidate' and 'Job Opening', So we can create rollup summary only on Candidate and Job Opening objects.<br>
- Roll-Up Summary requires a Master-Detail relationship.<br>
- Job Opening has a Lookup field called Client pointing to Account.<br>
- Application has Master-Detail relationships with Candidate and Job Opening<br>
- Salesforce doesn't support native Roll-Up Summary calculations across this Lookup relationship.<br>
- Roll-Up Summary fields can be created on Candidate and Job Opening to summarize Application records.<br>

----
## Day 4: Validation Rule and Formulas
   - VR: Experience_Not_Negative on Candidate object
   - VR: Job_Must_Be_Open on Application object
   - Formula Field: Meets Experience on Application object
  # Lessons Learned
  - Implementing Salesforce Validation Rules to maintain data integrity.
  - Using ISNEW() and ISPICKVAL() in validation formulas.
  - Creating cross-object formulas using parent relationship fields.
  - Translating recruitment business requirements into Salesforce configurations.
<br>
<b> Q: Why does the closed-job rule use ISNEW()?</b><br>
Ans: The ISNEW() function ensures the validation rule applies only when creating a new Application.<br>
<b> Q: What would go wrong without ISNEW() when a client closes a job that already has applications.</b><br>
Ans: Without ISNEW(), users could encounter validation errors when updating existing applications associated with closed jobs.<br>


----
## Day 5: Permission Sets and Field-Level Security
- Created a Permission Set: '	TB Hiring Manager' and 'TB Recruiter'
- Created new user 'Hiring manager' and assigned those permission sets.
- Configured custom object permissions for the Hiring Manager user.
- Granted Read, Create, and Edit permissions on required custom objects.
- Configured Field-Level Security (FLS) to control field visibility and edit access.
- Configured custom object tab visibility and Lightning App navigation.
- Verified custom object accessibility by logging in as the Hiring Manager.

 # Lessons Learned
- Understanding the difference between Profiles and Permission Sets.
- Granting custom object access without modifying standard profiles.
- Using Field-Level Security to restrict access to sensitive information.
- Understanding the difference between Object Permissions, Field-Level Security, and Record-Level Sharing.
- Managing user access using the principle of least privilege.<br>
<b>Q: If No Login link next to the user, Where to Find in the Setup page that lets administrators log in as any user and note its name.</b><br>
Ans: Navigate to Setup → Login Access Policies and enable Administrators Can Log in as Any User.
<img width="959" height="313" alt="image" src="https://github.com/user-attachments/assets/61631d4f-44ba-4d0c-8871-f2df37b0152b" />
<br>
<b> Q: Explain few reasons why companies prefer permission sets over creating many profiles.</b><br>
Ans: Permission Sets provide flexible, reusable access management without creating and maintaining multiple profiles.<br>
     Companies prefer Permission Sets because they offer:<br>
        1. Easy Maintenance: Reduce the complexity of managing multiple profiles.<br>
        2. Flexibility: Grant additional permissions based on user responsibilities.<br>
        3. Reusability: Assign the same Permission Set to multiple users.<br>
        4. Better Security: Support the principle of least privilege.<br>
        5. Scalability: Simplify access management as organizations grow.<br>
        6. Simplified Administration: Easily assign or revoke permissions without changing user profiles.<br>
<br>
<b> Q: What is the difference between Profiles and Permission Sets?</b><br>
Ans: Profiles define baseline user access, while Permission Sets grant additional permissions without modifying the user's profile. A user can have only one profile but can have multiple Permission Sets assigned.<br>
<b>  Q: Can a Permission Set restrict access granted by a Profile?</b><br>
Ans: No. Standard Permission Sets are additive and cannot remove permissions already granted through a Profile. To restrict access, adjust the existing permissions or use supported restriction mechanisms.<br>
<b> Q: What happens if a user has Object Read permission but no Field-Level Read access?</b><br>
Ans: The user can access the object and permitted records, but cannot view fields for which Field-Level Read access is not granted.<br>
<b>  Q: Why should we use Permission Sets instead of modifying standard Profiles?</b><br>
Ans: Permission Sets provide flexible, reusable, and manageable access control without changing the baseline permissions of users sharing the same profile.<br>

----
 ## Day 6: Flow on Application - Create Task - Activate and Test
 - Created a Flow on Application when Stage equals Interview.
- Created new resource 'Interview_Due_Date'
- Configured New Element 'Create Interview Task' setting the Field values.
- Executed Test Scenarios.
Test Result:
<img width="596" height="170" alt="image" src="https://github.com/user-attachments/assets/e0323911-abeb-4552-b62f-0ca889ce3394" />
<br>
<b> Q:Use the Flow’s Debug button on Arjun’s application (Stage: Applied). Read the output and explain in one line why no task was created?</b><br>
Ans: No Task was created because Arjun's Application is in the Applied stage, which does not meet the Flow's entry condition of Stage = Interview.<br>

# Lesson learned.
The Debug feature helps identify:<br>
- Whether entry conditions were satisfied.<br>
- Which Flow elements executed.<br>
- Which values were used.<br>
- Where execution failed.<br>
----
## Day 7: Apex/Anonymous code to Insert Candidate records and Application creation based on successfull candidate insertion.
- Code reference in sf30-talentbridge /Candidate Insertion
- SF Apex Class reference: https://iqvia119-dev-ed.trailblaze.my.salesforce.com/01pNS00000ZbqQ5YAJ
- Understood how to insert Full & Partial records with 'INSERT' AND Database.insert(.., false) -> people => new List<Candidate__c>
- Analyzed the Debug of the Apex execution.
# Lesson learned.
 - Issue: Apex DML insertion failed because a record violated an existing validation rule.
 - Root Cause: With INSERT Standard DML uses all-or-none behavior, causing the entire insertion to fail, even 1 record is failed.
 - Resolution: Implemented Database.insert(records, false) allows partial success, inserting valid records while capturing errors      for invalid records.
----
## Day 8: Duplicate Candidates - Apex with Collections (LIST, SET and MAP).
<img width="884" height="76" alt="image" src="https://github.com/user-attachments/assets/044501dd-0c81-4dba-bc4e-363fd142ebb8" />

# Lesson learned.
- How collections is used to handle duplicate values.
- Used a List to process Contact records.
- Used a Set to understand unique email values.
- Used a Map to group or retrieve Contacts based on email addresses.
- Explored duplicate email identification using Apex.
- Understood how collections simplify record processing.
  <br>
<b> Q: Why do we use toLowerCase() and trim()?</b><br>
Ans: Used toLowerCase() to make sure case difference don't affect the duplicate detection.<br>
<b> Q why does duplicateEmails return a Set, not a List?</b><br>
Ans: A Set stores only unique values, helps automatically preventing duplicates by which our need of each duplicate email address stored only once is fullfilled. Set also supports efficient membership checks using contains().
Where as List allows duplicates, So it is not apt here.
----
## Day 9: Queries and Query Categories.
SOQL is primarily for retrieving structured records.
<img width="959" height="277" alt="image" src="https://github.com/user-attachments/assets/177419ce-6883-455f-80f6-21ab9d4a13e2" />

SOSL is useful for searching text across multiple Salesforce objects.
<img width="865" height="241" alt="image" src="https://github.com/user-attachments/assets/aa0ff2e0-07dc-47db-8dcc-bf029255134a" />
<br>NOTE: These are practical SOSL features and patterns, not official distinct query types. Static and dynamic Apex examples run in Apex, not in the SOQL Query Editor.<br>
For details refer: https://github.com/Veeraraj85/sf30-talentbridge/blob/main/SF%20Queries%20-%20With%20Examples.xlsx 
<br>
<b> CHILD-TO-PARENT QUERY</b><br>
Ex1:<br>
 SELECT Name, Client__r.Name FROM Job_Opening__c WHERE Status__c = 'Open' AND Applicant_Count__c = 0<br>
 -> Here Field Client is a LKP field to Account.<br>
 <br>
Ex2:<br>
SELECT Name, Candidate__r.Name, Job_Opening__r.Name, Job_Opening__r.Client__r.Name FROM Application__c WHERE Stage__c = 'Interview'
<br>
-> Here Field Candidate is a MDR to Candidate.<br>
-> Here Field Job Opening is a MDR  to Job Opening.<br>
<b> PARENT-TO-CHILD QUERY</b><br>
Ex1:<br>
SELECT Name, (SELECT Name, Stage__c, Candidate__r.Name FROM Applications__r) FROM Job_Opening__c<br>
Ex2:<br>
SELECT Name, (SELECT Name, Stage__c, Candidate__r.Name FROM Applications__r) FROM Job_Opening__c<br>
<b>Aggregate Result</b><br>
for (AggregateResult row : [SELECT Stage__c, COUNT(Id) total FROM Application__c GROUP BY Stage__c])<br>
{<br>
    System.debug(row.get('Stage__c') + ': ' + row.get('total'));<br>
}<br>
<b>Q: Write a query with a bind variable: declare Decimal minYears = 2; and find candidates with Total_Experience__c >= :minYears. Why are bind variables safer than building the query as a string?</b><br>
Ans: <br>
<img width="362" height="141" alt="image" src="https://github.com/user-attachments/assets/afa86db4-dc71-48c5-aa93-b165e4915ac8" />

# Lesson learned - Bind varialbles:
- Prevents SOQL Injection: Bind variables safely handle values without treating them as executable SOQL syntax.
- Improves Readability: Queries are cleaner and easier to maintain.
- Avoids String Concatenation: No need to manually construct query strings.
- Handles Data Types: Salesforce automatically handles supported Apex variable types.
----
## Day 10: UPSERT with External ID field and Ternary Operator.
- Making Email as External ID in candidate object, used in Database.upsert(sheet, Candidate__c.Email__c, false); to Upsert by checking on Email field as External Id (Unique).
# Lesson learned
- Conditional Operator -> condition ? valueIfTrue : valueIfFalse;
- Conditional/Ternary operator is a shorter way of writing an if-else statement when you need to choose between two values.
- How to use Bind variables in SOQL
- Understanding return in void methods
  
                                                                                    ---> ## Day 11 to 20 in Next Folder
