![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
**Test Plan**  
**Version 1.0**  
# Test Plan

// table of content -- tbd

<Iteration/ Master> Test Plan
##	Introduction
###	Purpose
The purpose of the Iteration Test Plan is to gather all of the information necessary to plan and control the test effort for a given iteration. It describes the approach to testing the software, and is the top-level plan generated and used by managers to direct the test effort.
This Test Plan for the <Project Name> supports the following objectives:
•	[Identifies the items that should be targeted by the tests.
•	Identifies the motivation for and ideas behind the test areas to be covered.
•	Outlines the testing approach that will be used.
•	Identifies the required resources and provides an estimate of the test efforts.
•	Lists the deliverable elements of the test project.]
###	Scope
[Describe the levels of testingfor example, Unit, Integration, or Systemand the types of testingsuch as Functionality, Usability, Reliability, Performance, and Supportabilitythat will be addressed by this Test Plan. It is also important to provide a general indication of significant areas that will be excluded from scope, especially where the intended audience might otherwise reasonably assume the inclusion of those areas.
Note: Avoid placing detail here that you will repeat in sections 3, Target Test Items, and 4,Outline of Planned Tests.]
###	Intended Audience
[Provide a brief description of the audience for whom you are writing the Test Plan. This helps readers of your document identify whether it is a document intended for their use, and helps prevent the document from being used inappropriately.
Note: Document style and content often alters in relation to the intended audience.
This section should only be about three to five paragraphs in length.]
###	Document Terminology and Acronyms
[This subsection provides the definitions of any terms, acronyms, and abbreviations required to properly interpret the Test Plan. Avoid listing items that are generally applicable to the project as a whole and that are already defined in the project’s Glossary. Include a reference to the project’s Glossary in the References section.]
###	 References
[This subsection provides a list of the documents referenced elsewhere within the Test Plan. Identify each document by title, version (or report number if applicable), date, and publishing organization or original author. Avoid listing documents that are influential but not directly referenced. Specify the sources from which the “official versions” of the references can be obtained, such as intranet UNC names or document reference codes. This information may be provided by reference to an appendix or to another document.]
###	Document Structure
[This subsection outlines what the rest of the Test Plan contains and gives an introduction to how the rest of the document is organized. This section may be eliminated if a Table of Contents is used.]
##	Evaluation Mission and Test Motivation
 [Provide an overview of the mission and motivation for the testing that will be conducted in this iteration.]
###	Background
[Provide a brief description of the background surrounding why the test effort defined by this Test Plan will be undertaken. Include information such as the key problem being solved, the major benefits of the solution, the planned architecture of the solution, and a brief history of the project. Where this information is defined in other documents, you can include references to those other more detailed documents if appropriate. This section should only be about three to five paragraphs in length.]
###	Evaluation Mission
[Provide a brief statement that defines the mission for the evaluation effort in the current iteration. This statement might incorporate one or more concerns including:
•	find as many bugs as possible
•	find important problems, assess perceived quality risks
•	advise about perceived project risks
•	certify to a standard
•	verify a specification (requirements, design or claims)
•	advise about product quality, satisfy stakeholders
•	advise about testing
•	fulfill process mandates
•	and so forth
Each mission provides a different context to the test effort and alters the way in which testing should be approached.]
###	Test Motivators
[Provide an outline of the key elements that will motivate the testing effort in this iteration. Testing will be motivated by many thingsquality risks, technical risks, project risks, use cases, functional requirements, non-functional requirements, design elements, suspected failures or faults, change requests, and so forth.]
###	Target Test Items
The listing below identifies those test itemssoftware, hardware, and supporting product elements that have been identified as targets for testing. This list represents what items will be tested.
[Provide a high level list of the major target test items. This list should include both items produced directly by the project development team, and items that those products rely on; for example, basic processor hardware, peripheral devices, operating systems, third-party products or components, and so forth. Consider grouping the list by category and assigning relative importance to each motivator.]
##	Outline of Planned Tests
[This section provides a high-level outline of the testing that will be performed. The outline in this section represents a high level overview of both the tests that will be performed and those that will not.]
###	Outline of Test Inclusions
[Provide a high level outline of the major testing planned for the current iteration. Note what will be included in the plan and record what will explicitly not be included in the section titled Outline of Test Exclusions.]
###	Outline of Other Candidates for Potential Inclusion
[Separately outline test areas you suspect might be useful to investigate and evaluate, but that have not been sufficiently researched to know if they are important to pursue.]
###	Outline of Test Exclusions
[Provide a high level outline of the potential tests that might have been conducted but that have been explicitly excluded from this plan. If a type of test will not be implemented and executed, indicate this in a sentence stating the test will not be implemented or executed and stating the justification, such as:
•	“These tests do not help achieve the evaluation mission.”
•	“There are insufficient resources to conduct these tests.”
•	“These tests are unnecessary due to the testing conducted by xxxx.”
As a heuristic, if you think it would be reasonable for one of your audience members to expect a certain aspect of testing to be included that you will not or cannot address, you should note it’s exclusion: If the team agrees the exclusion is obvious, you probably don’t need to list it.]
##	Test Approach
[The Test Approach presents the recommended strategy for designing and implementing the required tests. Sections 3, Target Test Items, and 4, Outline of Planned Tests, identified what items will be tested and what types of tests would be performed. This section describes how the tests will be realized.
One aspect to consider for the test approach is the techniques to be used. This should include an outline of how each technique can be implemented, both from a manual and/or an automated perspective, and the criterion for knowing that the technique is useful and successful. For each technique, provide a description of the technique and define why it is an important part of the test approach by briefly outlining how it helps achieve the Evaluation Mission or addresses the Test Motivators.
Another aspect to discuss in this section is the Fault or Failure models that are applicable and ways to approach evaluating them.
As you define each aspect of the approach, you should update Section 10, Responsibilities, Staffing, and Training Needs, to document the test environment configuration and other resources that will be needed to implement each aspect.]
###	Initial Test-Idea Catalogs and Other Reference Sources
[Provide a listing of existing resources that will be referenced to stimulate the identification and selection of specific tests to be conducted. An example Test-Ideas Catalog is provided in the examples section of RUP.]
###	Testing Techniques and Types
####	Function Testing
[Function testing of the target-of-test should focus on any requirements for test that can be traced directly to use cases or business functions and business rules. The goals of these tests are to verify proper data acceptance, processing, and retrieval, and the appropriate implementation of the business rules. This type of testing is based upon black box techniques; that is verifying the application and its internal processes by interacting with the application via the Graphical User Interface (GUI) and analyzing the output or results. The following table identifies an outline of the testing recommended for each application.]
Technique Objective:	[Exercise target-of-test functionality, including navigation, data entry, processing, and retrieval to observe and log target behavior.]
Technique:	[Execute each use-case scenario’s individual use-case flows or functions and features, using valid and invalid data, to verify that:
•	 the expected results occur when valid data is used
•	 the appropriate error or warning messages are displayed when 	invalid data is used
•  	each business rule is properly applied]
Oracles:	[Outline one or more strategies that can be used by the technique to accurately observe the outcomes of the test. The oracle combines elements of both the method by which the observation can be made and the characteristics of specific outcome that indicate probable success or failure. Ideally, oracles will be self-verifying, allowing automated tests to make an initial assessment of test pass or failure, however, be careful to mitigate the risks inherent in automated results determination.]
Required Tools:	[The technique requires the following tools:
•	Test Script Automation Tool
•	base configuration imager and restorer
•	backup and recovery tools
•	installation-monitoring tools (registry, hard disk, CPU, memory, and so forth)
•	Data-generation tools]
Success Criteria:	[The technique supports the testing of:
•   	all key use-case scenarios
•  	all key features]
Special Considerations:	[Identify or describe those items or issues (internal or external) that impact the implementation and execution of  function test.]


####	User Interface Testing
[User Interface (UI) testing verifies a user’s interaction with the software. The goal of UI testing is to ensure that the UI provides the user with the appropriate access and navigation through the functions of the target-of-test. In addition, UI testing ensures that the objects within the UI function as expected and conform to corporate or industry standards.]

Technique Objective:	[Exercise the following to observe and log standards conformance and target behavior:
•	Navigation through the target-of-test reflecting business functions and requirements, including window-to-window, field-to- 	field, and use of access methods (tab keys, mouse movements, accelerator keys).
•	Window objects and characteristics can be exercised–such as menus, size, position, state, and focus.]
Technique:	[Create or modify tests for each window to verify proper navigation and object states for each application window and object.]
Oracles:	[Outline one or more strategies that can be used by the technique to accurately observe the outcomes of the test. The oracle combines elements of both the method by which the observation can be made and the characteristics of specific outcome that indicate probable success or failure. Ideally, oracles will be self-verifying, allowing automated tests to make an initial assessment of test pass or failure, however, be careful to mitigate the risks inherent in automated results determination.]
Required Tools:	[The technique requires the Test Script Automation Tool.]
Success Criteria:	[The technique supports the testing of each major screen or window that will be used extensively by the end user.]
Special Considerations:	[Not all properties for custom and third-party objects can be accessed.]

####	Performance Profiling
[Performance profiling is a performance test in which response times, transaction rates, and other time-sensitive requirements are measured and evaluated. The goal of Performance Profiling is to verify performance requirements have been achieved. Performance profiling is implemented and executed to profile and tune a target-of-test's performance behaviors as a function of conditions such as workload or hardware configurations.
Note:  Transactions in the following table refer to “logical business transactions”. These transactions are defined as specific use cases that an actor of the system is expected to perform using the target-of-test, such as add or modify a given contract.]

Technique Objective:	[Exercise behaviors for designated functional transactions or business functions under the following conditions to observe and log target behavior and application performance data:
•	normal anticipated workload
•	anticipated worst-case workload]
Technique:	•	[Use Test Procedures developed for Function or Business Cycle 	Testing.
•	Modify data files to increase the number of transactions or the scripts 	to increase the number of iterations that occur in each transaction.
•	Scripts should be run on one machine (best case to benchmark single 	user, single transaction) and should be repeated with multiple clients (virtual or actual, see Special Considerations below).]
Oracles:	[Outline one or more strategies that can be used by the technique to accurately observe the outcomes of the test. The oracle combines elements of both the method by which the observation can be made and the characteristics of specific outcome that indicate probable success or failure. Ideally, oracles will be self-verifying, allowing automated tests to make an initial assessment of test pass or failure, however, be careful to mitigate the risks inherent in automated results determination.]
Required Tools:	[The technique requires the following tools:
•	Test Script Automation Tool
•	an application performance profiling tool, such as Rational Quantify
•	installation-monitoring tools (registry, hard disk, CPU, memory, and so on
•	resource-constraining tools; for example, Canned Heat]
Success Criteria:	The technique supports testing:
•  	 Single Transaction or single user:  Successful emulation of the	transaction scripts without any failures due to test implementation 	problems.]
•	Multiple transactions or multiple users:  Successful emulation of the	workload without any failures due to test implementation 	problems.]
Special Considerations:	[Comprehensive performance testing includes having a background workload on the server.
There are several methods that can be used to perform this, including:  
• 	“Drive transactions” directly to the server, usually in the form of 	Structured Query Language (SQL) calls.
•	Create “virtual” user load to simulate many clients, usually several 	hundred. Remote Terminal Emulation tools are used to accomplish 	this load. This technique can also be used to load the network with 	“traffic”.
•	Use multiple physical clients, each running test scripts, to place a load 	on the system.
Performance testing should be performed on a dedicated machine or at a dedicated time. This permits full control and accurate measurement.
The databases used for Performance Testing should be either actual size or scaled equally.]
##	Entry and Exit Criteria
###	Test Plan
####	Test Plan Entry Criteria
[Specify the criteria that will be used to determine whether the execution of the Test Plan can begin.]
####	Test Plan Exit Criteria
 [Specify the criteria that will be used to determine whether the execution of the Test Plan is complete or that continued execution provides no further benefit.]
####	 Suspension and Resumption Criteria
[Specify the criteria that will be used to determine whether testing should be prematurely suspended or ended before the plan has been completely executed, and under what criteria testing can be resumed.]
###	Test Cycles
####	Test Cycle Entry Criteria
[Specify the criteria to be used to determine whether the test effort for the next Test Cycle of this Test Plan can begin.]
####	Test Cycle Exit Criteria
[Specify the criteria that will be used to determine whether the test effort for the current Test Cycle of this Test Plan is deemed sufficient.]
####	Test Cycle Abnormal Termination
[Specify the criteria that will be used to determine whether testing should be prematurely suspended or ended for the current test cycle, or whether the intended build candidate to be tested must be altered.]
##	Deliverables
[In this section, list the various artifacts that will be created by the test effort that are useful deliverables to the various stakeholders of the test effort. Don’t list all work products; only list those that give direct, tangible benefit to a stakeholder and those by which you want the success of the test effort to be measured.]
###	Test Evaluation Summaries
[Provide a brief outline of both the form and content of the test evaluation summaries, and indicate how frequently they will be produced.]
###	Reporting on Test Coverage
[Provide a brief outline of both the form and content of the reports used to measure the extent of testing, and indicate how frequently they will be produced. Give an indication as to the method and tools used to record, measure, and report on the extent of testing.]
###	Perceived Quality Reports
[Provide a brief outline of both the form and content of the reports used to measure the perceived quality of the product, and indicate how frequently they will be produced. Give an indication about to the method and tools used to record, measure, and report on the perceived product quality. You might include some analysis of Incidents and Change Request over Test Coverage.]
###	Smoke Test Suite and Supporting Test Scripts
[Provide a brief outline of the test assets that will be delivered to allow ongoing regression testing of subsequent product builds to help detect regressions in the product quality.]  
###	Additional Work Products
[In this section, identify the work products that are optional deliverables or those that should not be used to measure or assess the successful execution of the Test Plan.]
####	Detailed Test Results
[This denotes either a collection of Microsoft Excel spreadsheets listing the results determined for each test case, or the repository of both test logs and determined results maintained by a specialized test product.]
####	Additional Automated Functional Test Scripts
[These will be either a collection of the source code files for automated test scripts, or the repository of both source code and compiled executables for test scripts maintained by the test automation product.]
####	Test Guidelines
[Test Guidelines cover a broad set of categories, including Test-Idea catalogs, Good Practice Guidance, Test patterns, Fault and Failure Models, Automation Design Standards, and so forth.]
####	Traceability Matrices
[Using a tool such as Rational RequisistePro or MS Excel, provide one or more matrices of traceability relationships between traced items.]
##	Testing Workflow
[Provide an outline of the workflow to be followed by the Test team in the development and execution of this Test Plan.]
The specific testing workflow that you will use should be documented separately in the project's Development Case. It should explain how the project has customized the base RUP test workflow (typically on a phase-by-phase basis). In most cases, we recommend you place a reference in this section of the Test Plan to the relevant section of the Development Case. It might be both useful and sufficient to simply include a diagram or image depicting your test workflow.
More specific details of the individual testing tasks are defined in a number of different ways, depending on project culture; for example:
•	defined as a list of tasks in this section of the Test Plan, or in an accompanying appendix
•	defined in a central project schedule (often in a scheduling tool such as Microsoft Project)
•	documented in individual, "dynamic" to-do lists for each team member, which are usually too detailed to be placed in the Test Plan
•	documented on a centrally located whiteboard and updated dynamically
•	not formally documented at all
Based on your project culture, you should either list your specific testing tasks here or provide some descriptive text explaining the process your team uses to handle detailed task planning and provide a reference to where the details are stored, if appropriate.
For Master Test Plans, we recommend avoiding detailed task planning, which is often an unproductive effort if done as a front-loaded activity at the beginning of the project. A Master Test Plan might usefully describe the phases and the number of iterations, and give an indication of what types of testing are generally planned for each Phase or Iteration.
Note: Where process and detailed planning information is recorded centrally and separately from this Test Plan, you will have to manage the issues that will arise from having duplicate copies of the same information. To avoid team members referencing out-of-date information, we suggest that in this situation you place the minimum amount of process and planning information within the Test Plan to make ongoing maintenance easier and simply reference the "Master" source material.]
##	Environmental Needs
[This section presents the non-human resources required for the Test Plan.]
###	Base System Hardware
The following table sets forth the system resources for the test effort presented in this Test Plan.
[The specific elements of the test system may not be fully understood in early iterations, so expect this section to be completed over time. We recommend that the system simulates the production environment, scaling down the concurrent access and database size, and so forth, if and where appropriate.]
[Note:  Add or delete items as appropriate.]

System Resources
Resource	Quantity	Name and Type
Database Server		
—Network or Subnet		TBD
—Server Name		TBD
—Database Name		TBD
Client Test PCs		
—Include special configuration requirements		TBD
Test Repository		
—Network or Subnet		TBD
—Server Name		TBD
Test Development PCs		TBD
###	Base Software Elements in the Test Environment
The following base software elements are required in the test environment for this Test Plan.
[Note:  Add or delete items as appropriate.]
Software Element Name	Version	Type and Other Notes
NT Workstation		Operating System
Windows 2000		Operating System
Internet Explorer		Internet Browser
Netscape Navigator		Internet Browser
MS Outlook		eMail Client software
Network Associates McAfee Virus Checker		Virus Detection and Recovery Software

###	Productivity and Support Tools
The following tools will be employed to support the test process for this Test Plan.
[Note:  Add or delete items as appropriate.]
Tool Category or Type	Tool Brand Name	Vendor or In-house	Version
Test Management			
Defect Tracking			
ASQ Tool for functional testing			
ASQ Tool for performance testing			
Test Coverage Monitor or Profiler			
Project Management			
DBMS tools			

###	Test Environment Configurations
The following Test Environment Configurations needs to be provided and supported for this project.
Configuration Name	Description	Implemented in Physical Configuration
Average user configuration		
Minimal configuration supported		
Visually and mobility challenged		
International Double Byte OS		
Network installation (not client)		

##	Responsibilities, Staffing, and Training Needs
[This section presents the required resources to address the test effort outlined in the Test Plan—the main responsibilities, and the knowledge or skill sets required of those resources.]
###	People and Roles
This table shows the staffing assumptions for the test effort.
[Note:  Add or delete items as appropriate.]

Human Resources
Role	Minimum Resources Recommended
(number of full-time roles allocated)	Specific Responsibilities or Comments
Test Manager		Provides management oversight.
Responsibilities include:
•	planning and logistics
•	agree mission
•	identify motivators
•	acquire appropriate resources
•	present management reporting
•	advocate the interests of test
•	evaluate effectiveness of test effort
Test Analyst
		Identifies and defines the specific tests to be conducted.
Responsibilities include:
•	identify test ideas
•	define test details
•	determine test results
•	document change requests
•	evaluate product quality
Test Designer
		Defines the technical approach to the implementation of the test effort.
Responsibilities include:
•	define test approach
•	define test automation architecture
•	verify test techniques
•	define testability elements
•	structure test implementation
Tester		Implements and executes the tests.
Responsibilities include:
•	implement tests and test suites
•	execute test suites
•	log results
•	analyze and recover from test failures
•	document incidents
Test System Administrator		Ensures test environment and assets are managed and maintained.
Responsibilities include:
•	administer test management system
•	install and support access to, and recovery of, test environment configurations and test labs
Database Administrator, Database Manager		Ensures test data (database) environment and assets are managed and maintained.
Responsibilities include:
•	support the administration of test data and test beds (database).
Designer		Identifies and defines the operations, attributes, and associations of the test classes.
Responsibilities include:
•	defines the test classes required to support testability requirements as defined by the test team
Implementer		Implements and unit tests the test classes and test packages.
Responsibilities include:
•	creates the test components required to support testability requirements as defined by the designer

##	Iteration Milestones
[Identify the key schedule milestones that set the context for the Testing effort. Avoid repeating too much detail that is documented elsewhere in plans that address the entire project.]

Milestone	Planned      Start Date	Actual         Start Date	Planned        End Date	Actual           End Date
Iteration Plan agreed				
Iteration starts				
Requirements baselined				
Architecture baselined				
User Interface baselined				
First Build delivered to test				
First Build accepted into test				
First Build test cycle finishes				
[Build Two will not be tested]				
Third Build delivered to test				
Third Build accepted into test				
Third Build test cycle finishes				
Fourth Build delivered to test				
Fourth Build accepted into test				
Iteration Assessment review				
Iteration ends				

##	Risks, Dependencies, Assumptions, and Constraints
[List any risks that may affect the successful execution of this Test Plan, and identify mitigation and contingency strategies for each risk. Also indicate a relative ranking for both the likelihood of occurrence and the impact if the risk is realized.]
Risk	Mitigation Strategy	Contingency (Risk is realized)
Prerequisite entry criteria is not met.	<Tester> will define the prerequisites that must be met before Load Testing can start.

<Customer> will endeavor to meet prerequisites indicated by <Tester>.	•	Meet outstanding prerequisites
•	Consider Load Test Failure
Test data proves to be inadequate.	<Customer> will ensure a full set of suitable and protected test data is available.

<Tester> will indicate what is required and will verify the suitability of test data.	•	Redefine test data
•	Review Test Plan and modify
•	components (that is, scripts)
•	Consider Load Test Failure
Database requires refresh.	<System Admin> will endeavor to ensure the Database is regularly refreshed as required by <Tester>.	•	Restore data and restart
•	Clear Database

[List any dependencies identified during the development of this Test Plan that may affect its successful execution if those dependencies are not honored. Typically these dependencies relate to activities on the critical path that are prerequisites or post-requisites to one or more preceding (or subsequent) activities You should consider responsibilities you are relying on other teams or staff members external to the test effort completing, timing and dependencies of other planned tasks, the reliance on certain work products being produced.]
Dependency between	Potential Impact of Dependency	Owners
		
		
		

[List any assumptions made during the development of this Test Plan that may affect its successful execution if those assumptions are proven incorrect. Assumptions might relate to work you assume other teams are doing, expectations that certain aspects of the product or environment are stable, and so forth].
Assumption to be proven	Impact of Assumption being incorrect	Owners
		
		
		

[List any constraints placed on the test effort that have had a negative effect on the way in which this Test Plan has been approached.]
Constraint on	Impact Constraint has on test effort	Owners
		
		
		

##	Management Process and Procedures
[Outline what processes and procedures are to be used when issues arise with the Test Plan and its enactment.]
###	Measuring and Assessing the Extent of Testing
[Outline the measurement and assessment process to be used to track the extent of testing.]
###	Assessing the Deliverables of this Test Plan
[Outline the assessment process for reviewing and accepting the deliverables of this Test Plan]

###	Problem Reporting, Escalation, and Issue Resolution
[Define how process problems will be reported and escalated, and the process to be followed to achieve resolution.]
###	Managing Test Cycles
[Outline the management control process for a test cycle.]
###	Traceability Strategies
[Consider appropriate traceability strategies for:
•	Coverage of Testing against Specifications — enables measurement the extent of testing
•	Motivations for Testing — enables assessment of relevance of tests to help determine whether to maintain or retire tests
•	Software Design Elements — enables tracking of subsequent design changes that would necessitate rerunning tests or retiring them
•	Resulting Change Requests — enables the tests that discovered the need for the change to be identified and re-run to verify the change request has been completed successfully]
###	Approval and Signoff
[Outline the approval process and list the job titles (and names of current incumbents) that initially must approve the plan, and sign off on the plans satisfactory execution.]
