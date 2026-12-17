# sf30-talentbridge
Day 1 – Salesforce Developer Org Setup
Set up my Salesforce Developer Org for **TalentBridge**, a fictional recruitment agency, and created two client accounts.The platform was relatively easy to navigate. My key takeaway was to develop independent problem-solving skills by attempting tasks before researching solutions.
Day 2 - Job Openings
Implementation: Created the Job Openings custom object, Configured Client, Status and Minimum Experience fields, Created three job opening records, Customized list views and visible columns.
Day 3 - Candidates and Applications
Implementation :Created two custom objects: Candidates and Applications. Configured the required custom fields. Established Lookup and Master-Detail relationships. Configured the custom object tab for Candidates.
Day 4 - Rules That Protect the Data
Implementation :Created a validation rule to prevent negative years of experience. Implemented a validation rule to prevent new applications for closed job openings. Configured an eligibility indicator to identify candidates who meet the minimum experience requirements. Customised list views to display eligibility results.
Day 5 - Recruiters and Hiring Managers
Implementation : Configured Field-Level Security for the Application's Stage field. Created the TB Hiring Manager permission set with read-only access. Created the TB Recruiter permission set with Read, Create and Edit permissions. Explored user access through permission set assignments.
Day 6 - Interview Reminders with Salesforce Flow
Implementation: Created a Record-Triggered Flow on the Application object. Configured automation to create an interview reminder Task when an application moves to the Interview stage. Set the task priority to High and the due date to two days after creation. Assigned the task to the Job Opening owner and linked it to the relevant Application record.
