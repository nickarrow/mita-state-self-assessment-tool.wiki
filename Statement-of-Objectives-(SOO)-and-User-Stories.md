## Statement of Objectives
The overall goal of the MITA SS-A Tool is to streamline the MITA self-assessment process, improve collaboration and transparency, and provide states with a data-driven approach to MITA transformation and reporting.

Based on the user stories provided, the primary objectives for the MITA State Self-Assessment (SS-A) Tool are:

1. Enable secure, role-based access for state users to create, update, and manage their state's MITA self-assessments.
	1. Allow multiple state staff to simultaneously collaborate on the self-assessment.
	2. Provide the ability to save progress and resume work on self-assessments.
	3. Track the status of self-assessments (draft, submitted, needing updates, etc.).
	4. Assessments and data are stored and accessible through the tool, allowing for continuous updates and reuse.
2. Facilitate the MITA self-assessment process for states.
	1. Provide access to the latest MITA 4.0 business processes and maturity definitions within the tool.
	2. Allow state users to assign responsibility for completing different business areas to team members.
	3. Incorporate a decision tree to guide users on what and where to update in their self-assessment.
3. Enable efficient reporting and review of MITA self-assessments.
	1. Allow state users to export self-assessments or selected sections in PDF format for review and approval.
	2. Provide track changes functionality to review proposed updates before finalizing.
	3. Enable SMA leadership to review and approve updates without having to review the entire self-assessment.
4. Support data-driven MITA transformation planning and reporting.
	1. Generate reports that identify progress towards targeted MITA maturity levels for the state Medicaid enterprise.
	2. Provide the ability to create and update MITA roadmaps and the Concept of Operations to inform leadership and justify federal funding requests.

# SS-A Tool User Stories
## Priority 1 User Stories
### HOSTING - Need a user story about centrally storing SS-As 'somewhere'
1. As a State User I need to ensure my SS-A is stored securely so that my information is not shared outside of authorized stakeholders
2. As a State User I need my SS-A stored on “the cloud” so that when leadership transitions it is easy to access the most recent version of the SS-A
3. As a Federal Oversight Agency I need to be able to access state’s most recent SS-As so that I can ensure I am reviewing the latest information
4. As a state user I need be able to limit who can see versions of the SS-A when it is in draft form so that I can ensure the SS-A is not being shared outside of my organization prior to official sign-off
5. As a state user I need the SS-A Tool to be built on technology that is accepted as secure/usable/ and easily managed by my State IT Department so that I can allow state user to utilize the tool

### FIRST ASSESSMENT - Need a user story for doing a first-time MITA assessment
1. As a State User I need store the key elements of the architecture (incorporating Outcomes and ORBIT) ~~MITA 4.0 Business Processes uploaded into the tool so that I can reference the proposed Business Processes so that I have a reference point when documenting my state’s processes~~
2. As a State User I need to be able to reference the MITA Maturity definitions within the tool so that I am not toggling back and forth between multiple documents
3. As a Supervisor I need to be able to assign my staff to complete different Business Areas within the toll so that I can have different members of my team own responsibility for different sections of the MITA SS-A

### REPORTING- Need a user story for generating a maturity report
The MITA SS-A Tool should provide the Reporting capability for the SS-A.  Reports will be created from content that identifies the progress toward targeted MITA Maturity for the SMA Business Areas based on the most recent assessments completed. Users of the SS-A Reporting tool will include SMA MITA Business Analysts, Business Managers or Senior Leadership.  _It is assumed that SMA Executive Leader will not have to use the SS-A Tool but that there will be a capability to print out the reports for review and input._
1. As a SMA Business Analysts/Business Managers, I want to create and update the initial MITA Roadmap and Concept of Operations for the Medicaid Enterprise, so that it informs SMA Senior Leadership of current progress toward targeted MITA Maturity for the SMA, supports justification for Federal funding, provides data for various APDs.
2. SMA Senior Leadership, I want to review and update roadmaps based on updates to SMA objectives and milestones, so that it informs CMS on progress toward MITA Maturity, justifies requests for federal funds in APDs, supports SMA Strategic Plans for MES transformation.

## Priority 2 User Stories
### LOGIN - Need a user story about logging into the tool for the first time, what they do, see, look for.
1. As a state user I need to be able to access a tool that has my state’s information so that I can create, update, and report MITA state self-assessments.
2. As a state user I need to allow multiple state staff to access an SS-A tool so that multiple state folks can simultaneously work on state self-assessments.

### START/STOP/SAVE - Need a way to save progress, resume, submit, review. Different statuses.
1. As a state user, I need a tool that will save SS-A progress and allow me to resume SS-A work as a create and update state self-assessments.
2. As a state user, I need to know the status of my state self-assessments so that I know if they are current, submitted, or need updates.

### EXPORT/PRINT - Allow markup by hand, printouts, etc. of any section/portion of the tool
1. As a State User/Federal Reviewer I need to be able to export the MITA SS-A to PDF format so that I can review/print/email a finished version of the SS-A
2. As a State User/Reviewer I need to be able to export selected sections of the SS-A so that I can provide only relevant sections for review or approval
3. As a State User I need to be able to provide read only access to the tool so that users who should not be able to edit can review as necessary
4. As a State User I need the tool to have track changes so that I can see proposed changes before they are final
5. As a State User I need the tool the have track changes so that I can see if changes in our state Business Processes made updates to our MITA Maturity

### UPDATING AN ASSESSMENT - Need a user story for updating an assessment - Looking at specific business areas, sections, drivers.
1. As a State/Business user, I want a decision tree, so that I will know what and where I need to update my SS-A.
2. As a State/Business user, I want to be directed to the SS-A section that needs to be updated based on my responses, So that I can efficiently update my SS-A, and so my SML leader can efficiently review the updates
3. As a State/Business user, I want my SMA’s identified leader to be able to review updates without having to review the entire SS-A, so that my SMA’s identified leader can have awareness of updates and be able to agree to them prior to submission to CMS.
4. As a State/Business user, I want to know when my last SS-A was submitted to CMS, so that I can prioritize various deliverables to CMS based on due date.
5. As a State/Business user, I want to be able to save my updates until I am ready to submit, so that I can work incrementally vs. provide all updates at once.  Available time is rare!
6. As a State/Business user, I want a list of questions about my SMA that predicts if I may be required to make updates to my SS-A, so that I can systematically be confident on the rules without having to memorize them or wing it. (I envision this similar to Turbo Tax questions)