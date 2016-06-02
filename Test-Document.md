![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
**Test Plan**  
**Version 1.0**  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [Test Plan](#test-plan)
  - [	Introduction](#introduction)
    - [	Purpose](#purpose)
    - [	Scope](#scope)
    - [	Intended Audience](#intended-audience)
    - [	Document Structure](#document-structure)
  - [	Evaluation Mission and Test Motivation](#evaluation-mission-and-test-motivation)
    - [	Background](#background)
    - [	Evaluation Mission](#evaluation-mission)
    - [	Test Motivators](#test-motivators)
    - [	Target Test Items](#target-test-items)
  - [	Outline of Planned Tests](#outline-of-planned-tests)
    - [	Outline of Test Inclusions](#outline-of-test-inclusions)
    - [	Outline of Other Candidates for Potential Inclusion](#outline-of-other-candidates-for-potential-inclusion)
  - [	Test Approach](#test-approach)
    - [	Testing Techniques and Types](#testing-techniques-and-types)
      - [	Function Testing](#function-testing)
      - [	Unit Testing](#unit-testing)
      - [	Performance Profiling](#performance-profiling)
  - [	Entry and Exit Criteria](#entry-and-exit-criteria)
    - [	Test Plan](#test-plan)
      - [	Test Plan Entry Criteria](#test-plan-entry-criteria)
      - [	Test Plan Exit Criteria](#test-plan-exit-criteria)
  - [	Deliverables](#deliverables)
    - [	Test Evaluation Summaries](#test-evaluation-summaries)
    - [	Reporting on Test Coverage](#reporting-on-test-coverage)
    - [	Perceived Quality Reports](#perceived-quality-reports)
  - [	Testing Workflow](#testing-workflow)
  - [	Environmental Needs](#environmental-needs)
    - [	Base System Hardware](#base-system-hardware)
    - [	Base Software Elements in the Test Environment](#base-software-elements-in-the-test-environment)
    - [	Productivity and Support Tools](#productivity-and-support-tools)
    - [	Test Environment Configurations](#test-environment-configurations)
  - [	Responsibilities, Staffing, and Training Needs](#responsibilities-staffing-and-training-needs)
    - [	People and Roles](#people-and-roles)
  - [	Iteration Milestones](#iteration-milestones)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->




# Test Plan

<Iteration/ Master> Test Plan
##	Introduction
###	Purpose
Documentation of all testing used and implemented during the development of strebo, a web application to interact with several socialmedia networks.

###	Scope
The scope of the testing of our project consist of three parts: Unit testing the PHP backend on a webserver, functional testing the AngularJS frontend and profile testing the frontend.

###	Intended Audience
The intended audience of this test plan are project members and stakeholder. It shall provide all information needed to get an overview as well as to technically understand the testing.

###	Document Structure
[This subsection outlines what the rest of the Test Plan contains and gives an introduction to how the rest of the document is organized. This section may be eliminated if a Table of Contents is used.]
##	Evaluation Mission and Test Motivation

###	Background
By testing our project, we make sure that all changes to the sourcecode do not break the functionality. Also by integrating the test process in our deployment process, we make sure that only working versions of our project getting deployed. So the web application is always available.

###	Evaluation Mission
The evalution mission is to find bugs and logical errors as well as other issues like long loading and bad performance and take steps to solve these.

###	Test Motivators
Our motivation is to reduce quality risks and technical risks. This will help us to realize our use cases and to provide stability of our application.
###	Target Test Items
The listing below identifies those test items – software, hardware, and supporting product elements – that have been identified as targets for testing. This list represents what items will be tested.
* AngularJS Frontend
* PHP Backend

##	Outline of Planned Tests

###	Outline of Test Inclusions
Unit testing the PHP backend and functional testing as well as profile testing the frontend.
###	Outline of Other Candidates for Potential Inclusion
Stress testing the application, unit testing the frontend or profile testing the PHP backend might be potential test cases but these are not in scope of our testing process yet.

##	Test Approach

###	Testing Techniques and Types
####	Function Testing

|Technique Objective: | Proving that the functionalities of the Use Cases work on screen. |
|Technique:	| We use Behant and Mink for the functional testing of our php code, as our project is created using php. Behat uses feature files to set what is tested. |
|Oracles:| The tests run via Travis CI, each time there is a push to the master branch of the project. |
|Required Tools:| Commandline or IDE cappable of running behat / mink, as well as a HTML5 browser to display the screenflow. |
|Success Criteria:|	The Success Criteria is, that all Tests complete successfully. This means that all tested Use Cases work propperly. |
|Special Considerations:| n/a |


####	Unit Testing

|Technique Objective: | Proving that all functions work on a logical correct base for our PHP backend and that the code runs even after it got modified. |
|Technique:	| Writing PHPUnit Tests for backend and running of these tests. |
|Oracles:| The tests run via Travis CI, each time there is a push to the master branch of the project. |
|Required Tools:| PHPUnit and IDE cappable of running tests. |
|Success Criteria:|	The Success Criteria is, that all Tests complete successfully. This means that the logic is implemented propperly. |
|Special Considerations:| Not everything can be covered with Unit Tests. |

####	Performance Profiling

|Technique Objective: | Measures the time complexity of our app on clientside, as well as the frequency and the duration of function calls. |
|Technique:	| Using Chrome Developer Tools --> Profile Testing, to profile where the execution time is spent in our app's JavaScript functions. |
|Oracles:| Has to be executed manually on demand. |
|Required Tools:| Chrome Developer Tools, Angular Batarang (Chrome Extensiton) |
|Success Criteria:|	The Success Criteria is, that the used time is minimal. This means that the side is loading fast so that the user has a great experience in exploring our website. |
|Special Considerations:| This does not test the performance of the backend system. |

##	Entry and Exit Criteria
###	Test Plan

####	Test Plan Entry Criteria
This Test Plan can begin as soon as the development and build environment is set, all Use Cases are defined and the development has begun.

####	Test Plan Exit Criteria
If the work on the project "strebo" has ended, there is no further need for this Test Plan. This can occur because of a successful release or because the project got cancled.

##	Deliverables

###	Test Evaluation Summaries
Travis runs the functional and unit tests on each push. The generated evaluation summary can be found on our travis site. It can either fail, pass or error.  
TDB PICTURE INSERT
###	Reporting on Test Coverage
The Test report created on Travis is reported to Code Climate.  
TBD LINK CODE CLIMATE
###	Perceived Quality Reports
Sonar Qube and Code Climate generate quality reports and show the issues in our code.  
The Performance Profile Testing with Crome generates a JavaScript CPU Profile.  
TBD LINKS

##	Testing Workflow
We use PHPUnit for testing
As our build process supports testing, every push to the master branch causes the functional and unit tests to be run by Travis CI.
All the test results are reported to SonarQube as well as to Code Climate. Code Climate also receives the Code Coverage.
If the build and all quality reports were successful the project is deployed to our server.
If a build failed the creator of the build is notified to ensure that the issues are addressed immediately.

##	Environmental Needs

###	Base System Hardware
| Resource | Quantity | Name and Type |
| WebServer with PHP, Apache and node.js| 1 | strebo.net, Linux system |
| Test Environment | 3 | localhost, xampp |

###	Base Software Elements in the Test Environment
|Software Element Name | Version | Type and Other Notes |
|Ubuntu|14.04|Operating System|
|Apache|newest|WebServer|
|PHP|7.0.6 Threadsafe|Various packages enabled|
|Chrome|newest|Browser|
|PHP Storm|newest|IDE|
|Node|6.2.0|programm for js|

###	Productivity and Support Tools
| Tool Category or Type	| Tool Brand Name |Vendor or In-house | Version |
| Metrics | SonarQube | Sonar-Source | 4.5.7 |
| Metrics | Code Climate | Code Climate | newest |
	

###	Test Environment Configurations

|Configuration Name | Description | Implemented in Physical Configuration |
|Average user configuration|Number of users who are accessing the application at the same time|2 Users|
|Minimal configuration suppoted|Speed and power of the internet connection provided by the server host.|100Mbit/s|
|Minimal configuration supported|Performance of the application server and database server.|WebServer with 2GB RAM and Ubuntu 14.04 |

##	Responsibilities, Staffing, and Training Needs
###	People and Roles
This table shows the staffing assumptions for the test effort.

| Role | Resources | Specific Responsibilities or Comments
| Test Manager | Aram Parsegyan |Provides management oversight.  
Responsibilities include:
*	planning and logistics
*	agree mission
*	identify motivators
*	acquire appropriate resources
*	present management reporting
*	advocate the interests of test
*	evaluate effectiveness of test effort |
| Test Analyst | Fabian Retkowski| Identifies and defines the specific tests to be conducted.  
Responsibilities include:
*	identify test ideas
*	define test details
*	determine test results
*	document change requests
*	evaluate product quality |
|Test Designer | Aram Parsegyan | Defines the technical approach to the implementation of the test effort.
Responsibilities include:
*	define test approach
*	define test automation architecture
*	verify test techniques
*	define testability elements
*	structure test implementation |
| Tester | Fabian Retkowski, Aram Parsegyan, David Schreck| Implements and executes the tests.
Responsibilities include:
*	implement tests and test suites
*	execute test suites
*	log results
*	analyze and recover from test failures
*	document incidents |
|Test System Administrator| David Schreck |Ensures test environment and assets are managed and maintained.|
Responsibilities include:
*	administer test management system
*	install and support access to, and recovery of, test environment configurations and test labs|
|Implementer|Aram Parsegyan | Implements and unit tests the test classes and test packages.
Responsibilities include:
*	creates the test components required to support testability requirements as defined by the designer |

##	Iteration Milestones
|Milestone	Planned | Start Date | End Date |
|at least 20% test coverage | project start | 30.05.2016|
|test pass suites|project start|30.05.2016| 