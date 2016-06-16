![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
**Test Plan**  
**Version 1.1**  
# Test Document 
<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [1. Introduction](#1-introduction)
  - [	1.1 Purpose](#11-purpose)
  - [	1.2 Scope](#12-scope)
  - [1.3 References](#13-references)
  - [	1.3 Intended Audience](#13-intended-audience)
  - [	1.4 Background](#14-background)
  - [	1.5 Evaluation Mission](#15-evaluation-mission)
  - [	1.6 Test Motivators](#16-test-motivators)
  - [	1.7 Target Test Items](#17-target-test-items)
- [2. Outline of Planned Tests](#2-outline-of-planned-tests)
  - [	2.1 Outline of Test Inclusions](#21-outline-of-test-inclusions)
  - [	2.2 Outline of Other Candidates for Potential Inclusion](#22-outline-of-other-candidates-for-potential-inclusion)
- [3. Test Approach](#3-test-approach)
  - [	3.1 Testing Techniques and Types](#31-testing-techniques-and-types)
    - [3.1.1 Function Testing](#311-function-testing)
    - [3.1.2 Unit Testing](#312-unit-testing)
    - [3.1.3 Performance Profiling](#313-performance-profiling)
- [4. Entry and Exit Criteria](#4-entry-and-exit-criteria)
  - [	4.1 Test Plan](#41-test-plan)
    - [4.1.1 Test Plan Entry Criteria](#411-test-plan-entry-criteria)
    - [4.1.2 Test Plan Exit Criteria](#412-test-plan-exit-criteria)
- [4.2 Deliverables](#42-deliverables)
  - [	4.2.1 Test Evaluation Summaries](#421-test-evaluation-summaries)
  - [	4.2.2 Reporting on Test Coverage](#422-reporting-on-test-coverage)
  - [	4.2.3 Perceived Quality Reports](#423-perceived-quality-reports)
- [5. Testing Workflow](#5-testing-workflow)
- [6. Environmental Needs](#6-environmental-needs)
  - [6.1 Base System Hardware](#61-base-system-hardware)
  - [6.2 Base Software Elements in the Test Environment](#62-base-software-elements-in-the-test-environment)
  - [6.3 Productivity and Support Tools](#63-productivity-and-support-tools)
  - [6.4 Test Environment Configurations](#64-test-environment-configurations)
- [7. Responsibilities, Staffing, and Training Needs](#7-responsibilities-staffing-and-training-needs)
  - [	7.1 People and Roles](#71-people-and-roles)
- [8. Iteration Milestones](#8-iteration-milestones)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 1. Introduction
###	1.1 Purpose
Documentation of all testing used and implemented during the development of strebo, a web application to interact with several socialmedia networks.

###	1.2 Scope
The scope of the testing of our project consist of three parts: Unit testing the PHP backend on a webserver, functional testing the AngularJS frontend and profile testing the frontend.

###     1.3 References

* [Overview](https://github.com/strebo/strebo/wiki)
* [Wordpress](https://strebo.wordpress.com/)  
* [GitHub](https://github.com/strebo/strebo)  
* [Live Demo](http://www.strebo.net/)  
* [Scrum Board](http://jira.it.dh-karlsruhe.de:8080/secure/RapidBoard.jsparapidView=9&projectKey=STREB&view=planning.nodetail)  
* [Gantt Chart](https://github.com/strebo/strebo/blob/master/documentation/Strebo_GanttChart.pdf)
* [Software Requirements Specification](https://github.com/strebo/strebo/wiki/Software-Requirements-Specification)
* [Software Architecture Document](https://github.com/strebo/strebo/wiki/Software-Architecture-Document)
* [Test Plan](https://github.com/strebo/strebo/wiki/Test-Document)
* [Risk Management](https://github.com/strebo/strebo/wiki/Risk-Management)

Use Cases:

* [Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks)
* [Show item in a detail view](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-item-in-a-detail-view)
* [Show items as feed](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-as-feed)
* [Show items by social networks as decks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-by--social-networks-as-decks)
* [Show Trends of Supported Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-of-Supported-Networks)
* [Switch between different Views](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Switch-between-different-Views)
* [Search for Topics and hashtags](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Search-for-Topics-and-Hashtags)
* [Show Newsfeed of your Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Newsfeed-of-your-Networks)
* [Drag'n'Drop the deck view items](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Drag'n'Drop-the-deck-view-items)
* [Show Trends depending on Areas/Countries](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-depending-on-Areas-Countries)
* [Connect to the Supported Social Network Accounts](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-Supported-Social-Media-Network-Accounts)

###	1.3 Intended Audience
The intended audience of this test plan are project members and stakeholder. It shall provide all information needed to get an overview as well as to technically understand the testing.

###	1.4 Background
By testing our project, we make sure that all changes to the sourcecode do not break the functionality. Also by integrating the test process in our deployment process, we make sure that only working versions of our project getting deployed. So the web application is always available.

###	1.5 Evaluation Mission
The evalution mission is to find bugs and logical errors as well as other issues like long loading and bad performance and take steps to solve these.

###	1.6 Test Motivators
Our motivation is to reduce quality risks and technical risks. This will help us to realize our use cases and to provide stability of our application.
###	1.7 Target Test Items
The listing below identifies those test items – software, hardware, and supporting product elements – that have been identified as targets for testing. This list represents what items will be tested.
* AngularJS Frontend
* PHP Backend

## 2. Outline of Planned Tests

###	2.1 Outline of Test Inclusions
Unit testing the PHP backend and functional testing as well as profile testing the frontend.
###	2.2 Outline of Other Candidates for Potential Inclusion
Stress testing the application, unit testing the frontend or profile testing the PHP backend might be potential test cases but these are not in scope of our testing process yet.

## 3. Test Approach

###	3.1 Testing Techniques and Types
#### 3.1.1 Function Testing
|||
| --- | --- |
| **Technique Objective:** | Proving that the functionalities of the Use Cases work on screen. |  
| **Technique:** | We use Behant and Mink for the functional testing of our php code, as our project is created using php. Behat uses feature files to set what is tested. |  
| **Oracles:** | The tests run via Travis CI, each time there is a push to the master branch of the project. |  
| **Required Tools:** | Commandline or IDE cappable of running behat / mink, as well as a HTML5 browser to display the screenflow. |  
| **Success Criteria:** | The Success Criteria is, that all Tests complete successfully. This means that all tested Use Cases work propperly. |  
| **Special Considerations:**| n/a |


#### 3.1.2 Unit Testing
|||
| --- | --- |
| **Technique Objective:** | Proving that all functions work on a logical correct base for our PHP backend and that the code runs even after it got modified. |  
| **Technique:** | Writing PHPUnit Tests for backend and running of these tests. |  
| **Oracles:** | The tests run via Travis CI, each time there is a push to the master branch of the project. |  
| **Required Tools:** | PHPUnit and IDE cappable of running tests. |  
| **Success Criteria:** | The Success Criteria is, that all Tests complete successfully. This means that the logic is implemented propperly. |  
| **Special Considerations:** | Not everything can be covered with Unit Tests. |  

#### 3.1.3 Performance Profiling
|||
| --- | --- |
| **Technique Objective:** | Measures the time complexity of our app on clientside, as well as the frequency and the duration of function calls. |  
| **Technique:** | Using Chrome Developer Tools --> Profile Testing, to profile where the execution time is spent in our app's JavaScript functions. |  
| **Oracles:** | Has to be executed manually on demand. |  
| **Required Tools:** | Chrome Developer Tools, Angular Batarang (Chrome Extensiton) |  
| **Success Criteria:** | The Success Criteria is, that the used time is minimal. This means that the side is loading fast so that the user has a great experience in exploring our website. |  
| **Special Considerations:** | This does not test the performance of the backend system. |  

## 4. Entry and Exit Criteria
###	4.1 Test Plan

#### 4.1.1 Test Plan Entry Criteria
This Test Plan can begin as soon as the development and build environment is set, all Use Cases are defined and the development has begun.

#### 4.1.2 Test Plan Exit Criteria
If the work on the project "strebo" has ended, there is no further need for this Test Plan. This can occur because of a successful release or because the project got cancled.

## 4.2 Deliverables

###	4.2.1 Test Evaluation Summaries
Travis runs the functional and unit tests on each push. The generated evaluation summary can be found on our travis site. It can either fail, pass or error.

Automatic Travis CI PHPUnit Testing:

![](http://s33.postimg.org/swvwxu2nj/travisreport.png)

Travis Build: https://travis-ci.org/strebo/strebo/

Behat Testing Report (total 14 scenarios passing):

![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/Featurefile%20test.png)

###	4.2.2 Reporting on Test Coverage
The Test report created on Travis is reported to Code Climate.  

Test Coverage Report on Code Climate:

![](http://fs5.directupload.net/images/160616/8ss2v2q4.png)

Link: https://codeclimate.com/github/strebo/strebo/coverage

###	4.2.3 Perceived Quality Reports
Sonar Qube and Code Climate generate quality reports and show the issues in our code.  
The Performance Profile Testing with Crome generates a JavaScript CPU Profile. 

SonarQube Quality Report: 

![](http://s33.postimg.org/gwgfwyzfz/sonarqube.png)

Link: http://sonarqube.it.dh-karlsruhe.de/overview?id=5357

Code Climate Quality Report:

![](http://s33.postimg.org/thhdjrh0v/ccreport.png)

Link: https://codeclimate.com/github/strebo/strebo

Chrome Developer Tools Profiling:

![](http://s33.postimg.org/6cxpgjban/chromeprof.png)

Angular Batarang for Chrome:

![](http://s33.postimg.org/4tui674rz/angularprof.png)

## 5. Testing Workflow
We use PHPUnit for testing
As our build process supports testing, every push to the master branch causes the functional and unit tests to be run by Travis CI.
All the test results are reported to SonarQube as well as to Code Climate. Code Climate also receives the Code Coverage.
If the build and all quality reports were successful the project is deployed to our server.
If a build failed the creator of the build is notified to ensure that the issues are addressed immediately.

## 6. Environmental Needs

### 6.1 Base System Hardware
| Resource | Quantity | Name and Type |
| --- | --- | --- |
| WebServer with PHP, Apache and node.js | 1 | strebo.net, Linux system |
| Test Environment | 3 | localhost, xampp |

### 6.2 Base Software Elements in the Test Environment
| Software Element Name | Version | Type and Other Notes |
| --- | --- | --- |
| Ubuntu| 14.04| Operating System|
| Apache| newest| WebServer|
| PHP|  7.0.6 Thread-Safe| Various packages enabled|
| Chrome| newest| Browser|
| PHPStorm| newest| IDE|
| node.js | 6.2.0|  Serversided JavaScript |

### 6.3 Productivity and Support Tools
| Tool Category or Type	| Tool Brand Name | Vendor or In-house | Version |
| --- | --- | --- | --- |
| Metrics | SonarQube | Sonar-Source SA. | 4.5.7 |
| Metrics | Code Climate | Code Climate | newest |
| Testing | PHPUnit | Open Source | 5.3 |
| Profiling | Chrome | Google Inc. | newest |
| Profiling | Angular Batarang | Google Inc. | newest |
	

### 6.4 Test Environment Configurations

| Configuration Name | Description | Implemented in Physical Configuration |
| --- | --- | --- |
| Average user configuration| Number of users who are accessing the application at the same time| 1 User |
| Minimal configuration suppoted| Speed and power of the internet connection provided by the server host.| 100Mbit/s|
| Minimal configuration supported| Performance of the application server and database server. | WebServer with 2GB RAM and Ubuntu 14.04 |

## 7. Responsibilities, Staffing, and Training Needs
###	7.1 People and Roles
This table shows the staffing assumptions for the test effort.

| Role | Resources | Specific Responsibilities or Comments|
| --- | --- | --- |
| Test Manager | Aram Parsegyan | Provides management oversight. Responsibilities include: <ul> <li>planning and logistics</li><li>agree mission</li><li>identify motivators</li><li>acquire appropriate resources</li><li>present management reporting</li><li>advocate the interests of test</li><li>evaluate effectiveness of test effort</li></ul> |
| Test Analyst | Fabian Retkowski| Identifies and defines the specific tests to be conducted. Responsibilities include: <ul> <li>identify test ideas</li><li>define test details</li><li>determine test results</li><li>	document change requests</li><li>evaluate product quality</li></ul> |
| Test Designer | Aram Parsegyan | Defines the technical approach to the implementation of the test effort. Responsibilities include: <ul><li>define test approach</li><li>define test automation architecture</li><li>verify test techniques</li><li>define testability elements</li><li>structure test implementation</li></ul> |
| Tester | Fabian Retkowski, Aram Parsegyan, David Schreck| Implements and executes the tests. Responsibilities include: <ul><li>implement tests and test suites</li><li>execute test suites</li><li>log results</li><li>	analyze and recover from test failures</li><li>document incidents</li></ul> |
| Test System Administrator| David Schreck | Ensures test environment and assets are managed and maintained. Responsibilities include: <ul><li>administer test management system</li><li>install and support access to, and recovery of, test environment configurations and test labs</li></ul> |  
| Implementer | Aram Parsegyan | Implements and unit tests the test classes and test packages. Responsibilities include:<ul><li>creates the test components required to support testability requirements as defined by the designer</li></ul> |

## 8. Iteration Milestones
| Milestone	Planned | Start Date | End Date |
| --- | --- | --- |
| At least 20% Test Coverage | Project Start | 30.05.2016|
| Release Build Passes | Project Start | 30.05.2016 |