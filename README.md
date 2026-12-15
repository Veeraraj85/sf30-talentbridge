# sf30-talentbridge
sf30-talentbridge for 30 Days Challenge
Need to add a line every day, and real code.
from Week 4. Recruiters can then see your work, not just your posts
## Day 1: Salesforce Account Creation
Created Salesforce account and created 2 Accounts named 'Nimbus Software' and 'Orbit Fintech' 
### Lesson learned: 
- Creating Account records with Phone number and websites
- Data storage of the org can be found from Setup->Storage Usage.
  . Data Storage: 5 MB
  . File Storage: 20 MB
  . Big Object Storage: 10,00,000
## Q: Why might a recruitment agency care about storage?
Ans: A recruitment agency needs to manage storage because it handles large volumes of candidate records, resumes, job applications, and supporting documents. Proper storage management helps avoid Salesforce storage limits, control costs, and maintain efficient recruitment operations.

## Day 2: Custom Object Creation
  Created a Custom Object 'Job_Opening__c'
  ### Fields Created
  -Client (Lookup to Account)
  - Status (Picklist)
  - Min Experience (Number)
  ### Lessons Learned
  - Created three Job Opening records.
  - Created the "Open Jobs" list view.
  - Understood the purpose of Allow Activities.
 ## Q: Why did we tick Allow Activities?
Ans: It is to allow users to create and track Tasks, Events and Activity History associated with individual Job Opening records which helps recruiters manage their daily activities, such as following up with hiring managers, scheduling meetings, and tracking recruitment-related tasks.
By enabling this feature, we can maintain a history of activities associated with each Job Opening.

## Day 3: Object Relationships
  Created 2 new custom objects 
  - Candidate
  - Application
  ### Lessons Learned
  - Application objects acts as a Junction object between 'Job Opening' and 'Candidate' 
  - A Rollup summary Field 'Applicant Count' created that counts the number of Applications.
  - Understanding relationships between Job Opening and Candidate.
  ## Q: Why can't we create a Roll-Up Summary field on Account to count its Job Openings?
Ans: Salesforce supports native Roll-Up Summary fields when the parent and child objects have a Master-Detail relationship.
But Job openings has only a Lookup field 'Client' to Account by which SF doesnt allows to roll up summary logically.
Where as object Application has a Master Detail relationship fields 'Candidate' and 'Job Opening', So we can create rollup summary only on Candidate and Job Opening objects.
- Roll-Up Summary requires a Master-Detail relationship.
- Job Opening has a Lookup field called Client pointing to Account.
- Application has Master-Detail relationships with Candidate and Job Opening
- Salesforce doesn't support native Roll-Up Summary calculations across this Lookup relationship.
- Roll-Up Summary fields can be created on Candidate and Job Opening to summarize Application records.

  ## Day 4: Validation Rule and Formulas
   - VR: Experience_Not_Negative on Candidate object
   - VR: Job_Must_Be_Open on Application object
   - Formula Field: Meets Experience on Application object
  ### Lessons Learned
  - Implementing Salesforce Validation Rules to maintain data integrity.
  - Using ISNEW() and ISPICKVAL() in validation formulas.
  - Creating cross-object formulas using parent relationship fields.
  - Translating recruitment business requirements into Salesforce configurations.
## Q: Why does the closed-job rule use ISNEW()?
Ans: The ISNEW() function ensures the validation rule applies only when creating a new Application.
## Q: What would go wrong without ISNEW() when a client closes a job that already has applications.
Ans: Without ISNEW(), users could encounter validation errors when updating existing applications associated with closed jobs.

 ## Day 5:???????????????????

