# 1.0	INTRODUCTION:
This document provides a plan to Test JAWS application that includes both Backend (Python) and Frontend (Mac OS) applications. 
JAWS Application, users can check for shark attacks in the selected area, Learn more about different types of sharks.

System test front end application get the requested data from the backend software based on the request. System test applications works together with their respective interfaces and perform the functionality defined by the requirements.

Agile development method used here as development and unit/integration test are done continuously. Agile use user stories and priorities; any defects or observation found in requirement would affect test team, so the test should keep an eye on requirements changes. Which would affect the test development.

# 2.0	Reference documents:
2.1 Software Development Plan - Provides overall Development plan for the project.

2.2 Requirements - Provides the requirements for the system.

2.3 Interface Control Document - Defines the external/internal interfaces with detail.

2.4 Build- Software code.

# 3.0	SCOPE:
3.1	Verify the functionalities identified for user interface applications listed below
* 3.1.1	Display location of the shark attack reported.
* 3.1.2	Display different type of sharks.
* 3.1.3	Display page navigation.
* 3.1.4	Allow user to select the location to display shark attack.
* 3.1.5	Alert the user for shark attack based on subscription.

3.2	Frontend and Backend Interface part is verified to confirm the functionalities are working as expected.

3.3	Priorities are identified based on the project knowledge (Focused on configurations used by end-users), get the basic functionality working and the develop the more complicated and secure function required these fictionalities are listed in order below
* 3.3.1	Check different type of shark’s and knowledge information display.
* 3.3.2	Check shark attacks position display.
* 3.3.3	Check all the API’s used for interfaces.
* 3.3.4	Check the page navigation.
* 3.3.5	Check the user location preference.
# 4.0	Testing Approach:
## 4.1	key factors:
* 4.1.1	Functionality: All the required functionals needs to be implemented otherwise system is consider as not complete. 
* 4.1.2	Availability: System cannot have higher down time; app is used by user around the world.
* 4.1.3	Response time: system should be able to respond as per the defined requirement. 
* 4.1.4	Agile Development approach: Development follows agile approach as the it allows small team to develop and continuously integration and deliver, as fast as two weeks iteration. (Build over time)
## 4.2	key risks:
* 4.2.1	Staffing - Need to revisit the scope of test based of team availability.
* 4.2.2	Technology
* 4.2.3	Availability of test support Software/Hardware
* 4.2.4	Schedule
* 4.2.5	Assumptions - Requirement document is completed and approved.
## 4.3	Success criteria:
* 4.3.1	Requirement document captured all the required needs, reviewed, approved by all stakeholders.
* 4.3.2	Test traced to the requirements/user stories with pass/fail criteria. Every requirement should have at least one test.
* 4.3.3	Competed system & user/External beta testing without failure.
## 4.4	Contingency plans:
* 4.4.1	Communicate with the project management team for follow up and update the schedule to include the slippage.
* 4.4.2	Monitor the Test and development progress and if the Plan deviates from the actual rate +/- 15 %.
* 4.4.3	 Check the project plan, report the management, and update plan if required and analysis the reason for the deviation and share the outcome of analysis and update the plan as applicable.
* 4.4.4	Reach out expert teams in case of challenges in implementation.
## 4.5	Pass/fail criteria:
* 4.5.1	Each test traced to requirement has expected result. If the expected result match with the observed result, then the test is considered as PASS otherwise FAIL.
* 4.5.2	 One exception is that at times certain test cannot be executed due the limitation or problems due other requirement/code dependencies, if this case is detected then the test is considered “Blocked” until its ready for execution.
* 4.5.3	Testing is done using Automation, so the PASS/FAIL/Blocked is done by assertion. 
## 4.6	Entry/exit criteria and checkpoints:
* 4.6.1	User documentations are required to enter requirement phase.
* 4.6.2	We follow agile development method; user stories are created for all the required task and priorities are set by the product owner and team implement the stories bases on the priority.
* 4.6.3	Each user stories have multiple steps like normal plan driven approach
* 4.6.4	Requirements are reviewed, findings are fixed and approved before proceeding to Design & Architecture phase.
* 4.6.5	Design & Architecture is reviewed, findings are fixed and approved before proceeding to Coding.
* 4.6.6	Tests (unit/Integration/system) written before the code is written(possibly).  Tests run while developing code (Agile)
* 4.6.7	Software development environment is available. 
* 4.6.8	Code development complete and reviewed, findings are fixed and approved before proceeding to Unit testing.
* 4.6.9	Unit Test environment is available which can support integration testing
* 4.6.10	Software modules must pass all automated unit tests before Continuous integration
* 4.6.11	Continuous integration of code and test is performed for each user story.
* 4.6.12	System Test:
* * 4.6.12.1	System Test environment is ready, system requirements/user document, Test plans written and reviewed with explicit pass/fail criteria.
* * 4.6.12.2	Integration test is completed(passed) and software released with failures or other findings.
* 4.6.13	System test development is done parallel while the development team is working to get the code developed and the integration tested.
* 4.6.14	100% test are executed and <2% failures are considered as the exit criteria for system test.
* 4.6.15	System testing is performed on only available functionalities.
* 4.6.16	After completing the system testing is done in order after each stage finding is fixed and completed before preceding to the next stage
* * 4.6.16.1	Usability 
* * 4.6.16.2	Security 
* * 4.6.16.3	Performance 
* * 4.6.16.4	Relatability  
## 4.7	Test deliverables:
* 4.7.1	Requirements, Code, Test Reports, approval
* 4.7.2	Metric’s
* * 4.7.2.1	Testing progress
* * 4.7.2.1.1	Test Planned, Passed vs Blocked
* 4.7.2.2	Defect arrival rate/close rate  
* * 4.7.2.2.1	Defects opened/ closed over time
* * 4.7.2.2.2	Defect Backlog
* 4.7.2.3	Reliability Metrics 
* * 4.7.2.3.1	 Failure Intensity vs. Failure Intensity Objective
* 4.7.2.4	Quality metric
* * 4.7.2.4.1	 Defect Density prediction
## 4.8	Testing budget:
40% of the total budget - verification takes 60 of software budget approximately. But we are doing a project with freeware and limited free could storage this section is not applicable. 
## 4.9	Tools:
* 4.9.1	Unit/Integration testing tool:
* * 4.9.1.1	Unittest – Python 
* * 4.9.1.2	Swift/XCtest -Xcode
* 4.9.2	Integration testing tool
* * 4.9.2.1	Travis CI
* 4.9.3	Configuration management tools:
* * 4.9.3.1	Github for requirements/user stories, documents, code, Test and results.
* 4.9.4	Bug tracking tools:
* * 4.9.4.1	GitHub Stories
* 4.9.5	Security testing
* * 4.9.5.1	OWASP
* 4.9.6	Performance testing
* * 4.9.6.1	JMeter
* 4.9.7	Code coverage
* * 4.9.7.1	 Coverage.py
* * 4.9.7.2	 Xcode inbuilt coverage option
* 4.9.8	Database Testing
* * 4.9.8.1	TestingWhiz
* 4.9.9	Static analysis
* * 4.9.9.1	Pylint
## 4.10	Automation strategy:
Unit/Integration Tests are developed in unittest/XCTest tool(s) and these tests are automatable, which take lesser time to rerun any/all/chosen test based one the unit or continuous integration testing (Travis CI), Test results can be captured and analyzed at the end of execution.
# 5.0	Testing Strategy:
## 5.1	Requirement reviews:
A formal review of a work product by peers with the purpose of detecting defects early in the development lifecycle, review is performed when the item is complete and ready to baseline.
* 5.1.1	Inspections- Focus inspections on new work products or highly critical changes
* 5.1.2	Peer reviews 
* 5.1.3	Checklist - TBD
* 5.1.4	Architecture Review 
* 5.1.5	Traceability -Forward and Backward traceability- TBD 
## 5.2	Design reviews:
* 5.2.1	Inspections- Focus inspections on new work products or highly critical changes
* 5.2.2	Peer reviews 
* 5.2.3	Checklist
* 5.2.4	Design Architecture Review – done by independent experts
## 5.3	Unit testing (Alpha):
* 5.3.1	Unit Test - code written by the developer to test a small part of the functionality of a method
* 5.3.2	Each unit test should have only one testing purpose
* 5.3.3	There will usually be multiple unit tests per method 
* 5.3.4	Unit tests should consistently return the same results
* 5.3.5	Unit tests should be isolated from environmental dependencies
* 5.3.6	Unit tests are intended for execution in an automated pipeline
* 5.3.7	Unit tests should “cover” the majority of a program’s functionality
* 5.3.8	Unit testing is performed prior to any integration testing
* 5.3.9	Unit tests can serve as developer documentation
* 5.3.10	Arrange, Act, Assert testing pattern 
## 5.4	Integration testing:
* 5.4.1	Continuous integration as we follow agile principles 
* 5.4.2	Maintain a single source code base repository
* 5.4.3	Automate the build process
* 5.4.4	Automate testing of new builds
* 5.4.5	Frequent code commits from all developers
* 5.4.6	Build and test in deployment environment
* 5.4.7	Keep builds fast
* 5.4.8	Fix build problems quickly
* 5.4.9	Make it easy for everyone to get latest build.
## 5.5	Usability testing:
* 5.5.1	Create a test plan
* 5.5.2	Gather representative users
* 5.5.3	Ask them to perform relevant tasks 
* 5.5.4	Observe their behavior
* 5.5.5	Collect measurements
* * 5.5.5.1	What is easy for them to do?
* * 5.5.5.2	What’s hard to accomplish?
* * 5.5.5.3	Do they “get it”?
* * 5.5.5.4	Ask questions, but let the user drive the conversation
* 5.5.6	Report results
* 5.5.7	Iterate to improve your design
* 5.5.8	Testing can and should be done early and often
* 5.5.9	Use test subjects who will be “typical users” for best results
* 5.5.10	Goal is to understand learnability, efficiency, memorability, errors, and satisfaction
## 5.6	Performance testing:
* 5.6.1	Performance – Conformance to performance of the requirements 
* 5.6.2	Stress – Performance at and beyond the expected loads 
* 5.6.3	Load – Performance characteristic with various loads 
* 5.6.4	Endurance - Performance characteristic over long period of time.
## 5.7	Reliability testing:
* 5.7.1	Mean time between failures during a specific period of time.
## 5.8	System testing:
* 5.8.1	Test cases are written from the functional/system requirements focused on the system behavior, done at the Blackbox or system level with no visibility to code 
* 5.8.2	Ensure all requirements map to test cases
* 5.8.3	Use equivalence classes to cut down on the number of tests
* 5.8.4	Generate a test case for distinct types of output of the program
* 5.8.5	Identify fault prone code
* 5.8.6	Look for special cases and “tricky” situations
* 5.8.7	Identify a manageable, but effective set of test cases
## 5.9	Test Architecture: 
Test Suite - Group of related tests used to validate a related group of requirements or functions
Tests: One or more test cases that focuses on a single requirement or function
Test Case: Smallest unit of testing that can be executed beginning to end.  Includes set of test inputs, execution conditions, expected results
* 5.9.1	Test Focused on:
* * 5.9.1.1	Functionality
* * 5.9.1.2	Performance
* * 5.9.1.3	Safety
* * 5.9.1.4	Reliability
* * 5.9.1.5	Usability
## 5.10	Automated Regression testing:
Travis CI does the continuous automation test and update the results on the front page of Project.
## 5.11	Alpha/beta tests:
* 5.11.1	Objective is to find problems through controlled introduction before 
* 5.11.2	Test is performed on Backend and Front end (Mobile) application separately.
# 6.0	Environment Requirements:
 	Defined in Development/Test Environment:[Environment ](https://github.com/sriksrik7/Jaws/wiki/Development-Test-Environment:)
# 7.0	Testing Progress:
Progress is determined by comparing the actual test execution vs the original plan. Here No of test Planned vs Executed vs Passed would be plotted over the time in s curve to determine the progress. 

 These are the below shipping criteria assumed, 
Reliability:
* a.	<= 2 failures per day expected in operation
* System Test Complete:   
* b.	>= 100% tests executed
* c.	>=98% tests passed
* d.	<= 2 open defects

Indicators from all these dimensions also need to be considered before the system is ready to be released:

* a.	System stability/reliability/availability
* b.	Defect volume
* c.	Outstanding critical problems
* d.	Feedback from early customer programs

Metric helps to determine when the software is expected to be delivered based on the criteria defined.

# 8.0	Schedules:
This program is designed to follow agile process, so the design and test will start at the same time, but the system test development environment need to be completed before proceeding to write the test, here each phase is considered to complete only if all the finding are addressed. 
Dry Run and Formal tests are separated before the delivery all the system test must be executed in the final software with all the Dryrun fixes before delivery.
Overall plan layout is in Github for JAWS repository. 
# 9.0	Approvals
* 9.1	Lead Software Developer
* 9.2	Lead Software Tester
* 9.3	Project Lead
* 9.4	Program Manger
 
*After the internal approval the customer team must agree on the plan too

* 9.5	Customer representative (Professor)
