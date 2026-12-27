sf30-talentbridge for 30 Days Challenge.
----
## Day 11-To-20 Covered:
- Governor Limits
----
## Salesforce Governor Limits
- TBU

---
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


