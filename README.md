# sf30-talentbridge
sf30-talentbridge for 30 Days Challenge
Need to add a line every day, and real code.
from Week 4. Recruiters can then see your work, not just your posts
## Day 1: Salesforce Account Creation
Created Salesforce account and created 2 Accounts named 'Nimbus Software' and 'Orbit Fintech' 
Lesson learned: 
- Creating Account records with Phone number and websites
- Data storage of the org can be found from Setup->Storage Usage.
  . Data Storage: 5 MB
  . File Storage: 20 MB
  . Big Object Storage: 10,00,000
Q: Why might a recruitment agency care about storage?
Ans: A recruitment agency needs to manage storage because it handles large volumes of candidate records, resumes, job applications, and supporting documents. Proper storage management helps avoid Salesforce storage limits, control costs, and maintain efficient recruitment operations.

## Day 2: Custom Object Creation
  Created a Custom Object 'Job_Opening__c' with below fields 
  Account Lookup Field: 'Client'.
  Picklist Field: 'Status'.
  Number Field: 'Min Experience'.
  Three Job Opening records and a list view "Open Jobs"
  Q: Why did we tick Allow Activities?
  Ans: It is to allow users to create and track Tasks, Events and Activity History associated with individual Job Opening records which helps recruiters manage their daily activities, such as following up with hiring managers, scheduling meetings, and tracking recruitment-related tasks.
By enabling this feature, we can maintain a history of activities associated with each Job Opening.

## Day 3: Object Relationships
  Created 2 new objects 'Candidate' and 'Application'
  Where Application objects plays as a Junction object between 'Job Opening' and 'Candidate' and has a Rollup summary Field 'Applicant Count' that counts the number of Applications.
  
  
