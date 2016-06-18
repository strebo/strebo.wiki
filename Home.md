![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
#Overview
**Hint**: Please write us if a link is not working.

Our Final Paper you will find [here](https://1drv.ms/w/s!AktnWDhNa6JJhp4NhJDLZpw-nYBPqw).  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

  - [1. Overall Use Case Diagram](#1-overall-use-case-diagram)
  - [2. Use Cases](#2-use-cases)
    - [2.1 Semester 1:](#21-semester-1)
      - [2.1.1 [Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks)](#211-connect-to-the-supported-social-networkshttpsgithubcomstrebostrebowikiuse-case--connect-to-the-supported-social-networks)
      - [2.1.2 [Show item in a detail view](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-item-in-a-detail-view)](#212-show-item-in-a-detail-viewhttpsgithubcomstrebostrebowikiuse-case--show-item-in-a-detail-view)
      - [2.1.3 [Show items as feed](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-as-feed)](#213-show-items-as-feedhttpsgithubcomstrebostrebowikiuse-case--show-items-as-feed)
      - [2.1.4 [Show items by social networks as decks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-by--social-networks-as-decks)](#214-show-items-by-social-networks-as-deckshttpsgithubcomstrebostrebowikiuse-case--show-items-by--social-networks-as-decks)
      - [2.1.5 [Show Trends of Supported Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-of-Supported-Networks)](#215-show-trends-of-supported-networkshttpsgithubcomstrebostrebowikiuse-case--show-trends-of-supported-networks)
      - [2.1.6 [Switch between different Views](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Switch-between-different-Views)](#216-switch-between-different-viewshttpsgithubcomstrebostrebowikiuse-case--switch-between-different-views)
    - [2.2 Semester 2:](#22-semester-2)
      - [2.2.1 [Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks)](#221-connect-to-the-supported-social-networkshttpsgithubcomstrebostrebowikiuse-case--connect-to-the-supported-social-networks)
      - [2.2.2 [Search for Topics and hashtags](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Search-for-Topics-and-Hashtags)](#222-search-for-topics-and-hashtagshttpsgithubcomstrebostrebowikiuse-case--search-for-topics-and-hashtags)
      - [2.2.3 [Show Newsfeed of your Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Newsfeed-of-your-Networks)](#223-show-newsfeed-of-your-networkshttpsgithubcomstrebostrebowikiuse-case--show-newsfeed-of-your-networks)
      - [2.2.4 [Drag'n'Drop the deck view items](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Drag'n'Drop-the-deck-view-items)](#224-dragndrop-the-deck-view-itemshttpsgithubcomstrebostrebowikiuse-case--dragndrop-the-deck-view-items)
      - [2.2.5 [Show Trends depending on Areas/Countries](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-depending-on-Areas-Countries)](#225-show-trends-depending-on-areascountrieshttpsgithubcomstrebostrebowikiuse-case--show-trends-depending-on-areas-countries)
      - [2.2.6 [Connect to the Supported Social Network Accounts](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-Supported-Social-Media-Network-Accounts)](#226-connect-to-the-supported-social-network-accountshttpsgithubcomstrebostrebowikiuse-case--connect-to-supported-social-media-network-accounts)
  - [3. [Software Requirements Specification](https://github.com/strebo/strebo/wiki/Software-Requirements-Specification)](#3-software-requirements-specificationhttpsgithubcomstrebostrebowikisoftware-requirements-specification)
  - [4. Testing](#4-testing)
    - [4.1 [Test Plan](https://github.com/strebo/strebo/wiki/Test-Document)](#41-test-planhttpsgithubcomstrebostrebowikitest-document)
    - [4.2 [Feature Files On GitHub](https://github.com/strebo/strebo/tree/master/features)](#42-feature-files-on-githubhttpsgithubcomstrebostrebotreemasterfeatures)
    - [4.3 [Unit Tests On GitHub](https://github.com/strebo/strebo/tree/master/tests)](#43-unit-tests-on-githubhttpsgithubcomstrebostrebotreemastertests)
    - [4.4 [Travis CI: Test Log](https://travis-ci.org/strebo/strebo)](#44-travis-ci-test-loghttpstravis-ciorgstrebostrebo)
    - [4.5 Lifecycle Management and Metrics](#45-lifecycle-management-and-metrics)
      - [4.5.1 [Code Climate](https://codeclimate.com/github/strebo/strebo)](#451-code-climatehttpscodeclimatecomgithubstrebostrebo)
      - [4.5.2 [Code Coverage On Code Climate](https://codeclimate.com/github/strebo/strebo/coverage)](#452-code-coverage-on-code-climatehttpscodeclimatecomgithubstrebostrebocoverage)
      - [4.5.3 [SonarQube](http://193.196.7.25/overview?id=5357)](#453-sonarqubehttp193196725overviewid5357)
      - [4.5.4 [Metric Analysis](https://github.com/strebo/strebo/wiki/Metrics)](#454-metric-analysishttpsgithubcomstrebostrebowikimetrics)
  - [5. Project Plan](#5-project-plan)
    - [5.1 Gantt Chart](#51-gantt-chart)
    - [5.2 [Jira Sprints](http://jira.it.dh-karlsruhe.de:8080/secure/RapidBoard.jspa?rapidView=9&view=reporting&chart=burndownChart&sprint=199&estimate=field_timeestimate)](#52-jira-sprintshttpjiraitdh-karlsruhede8080securerapidboardjsparapidview9&viewreporting&chartburndownchart&sprint199&estimatefield_timeestimate)
      - [5.2.1 Sprint 5](#521-sprint-5)
      - [5.2.2 Sprint 8](#522-sprint-8)
      - [5.2.3 Sprint 11](#522-sprint-11)
    - [5.3 [Function Point and Use Case Effort Estimation](https://github.com/strebo/strebo/wiki/Function-Point-and-Use-Case-Effort-Estimation)](#53-function-point-and-use-case-effort-estimationhttpsgithubcomstrebostrebowikiuse-case-effort-estimation)
    - [5.4 [Function Points – Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table)](#54-function-points-%E2%80%93-complexity-adjustment-tablehttpsgithubcomstrebostrebowikifp--complexity-adjustment-table)
    - [5.5 Time Spending Report (Member Breakdown)](#55-time-spending-report-member-breakdown)
  - [6. Ability to Execute](#6-ability-to-execute)
    - [6.1 [Demo](http://strebo.net/)](#61-demohttpstrebonet)
    - [6.2 [Installation](https://github.com/strebo/strebo/blob/master/README.md)](#62-installationhttpsgithubcomstrebostreboblobmasterreadmemd)
  - [7. [Software Architecture Document](https://github.com/strebo/strebo/wiki/Software-Architecture-Document)](#7-software-architecture-documenthttpsgithubcomstrebostrebowikisoftware-architecture-document)
  - [8. [Risk Management](https://1drv.ms/x/s!AktnWDhNa6JJhp4JGe4I_h0l_pyWrA)](#8-risk-managementhttps1drvmsxsaktnwdhna6jjhp4jge4i_h0l_pywra)
  - [9. [Presentation](https://1drv.ms/p/s!AktnWDhNa6JJhpsFQ5tFQf8hU9JK1w)](#9-presentationhttps1drvmspsaktnwdhna6jjhpsfq5tfqf8hu9jk1w)
  - [10. Blog Entries](#10-blog-entries)
    - [10.1 [Vision](https://strebo.wordpress.com/2015/09/29/vision/)](#101-visionhttpsstrebowordpresscom20150929vision)
    - [10.2 Week 1: [Team Roles and Technologies](https://strebo.wordpress.com/2015/10/05/team-roles/)](#102-week-1-team-roles-and-technologieshttpsstrebowordpresscom20151005team-roles)
    - [10.3 Week 2: [Software Requirements Specification](https://strebo.wordpress.com/2015/10/18/software-requirements-specification/)](#103-week-2-software-requirements-specificationhttpsstrebowordpresscom20151018software-requirements-specification)
    - [10.4 Week 3: [Use Case Specifications](https://strebo.wordpress.com/2015/10/25/use-case-specications/)](#104-week-3-use-case-specificationshttpsstrebowordpresscom20151025use-case-specications)
    - [10.5 Week 4: [Gherkin: feature files](https://strebo.wordpress.com/2015/11/02/behat-feature-files/)](#105-week-4-gherkin-feature-fileshttpsstrebowordpresscom20151102behat-feature-files)
    - [10.6 Week 5: [UML Class Diagram](https://strebo.wordpress.com/2015/11/08/uml-class-diagram/)](#106-week-5-uml-class-diagramhttpsstrebowordpresscom20151108uml-class-diagram)
    - [10.7 Week 6: [Software Architecture Document](https://strebo.wordpress.com/2015/11/16/software-architecture-document/)](#107-week-6-software-architecture-documenthttpsstrebowordpresscom20151116software-architecture-document)
    - [10.8 Week 7: [Jira](https://strebo.wordpress.com/2015/11/23/jira/)](#108-week-7-jirahttpsstrebowordpresscom20151123jira)
    - [10.9 Week 8: [Gantt Chart](https://strebo.wordpress.com/2015/11/29/gant-chart/)](#109-week-8-gantt-charthttpsstrebowordpresscom20151129gant-chart)
    - [10.10 [Midterm Project Report](https://strebo.wordpress.com/2015/12/22/midterm-project-report/)](#1010-midterm-project-reporthttpsstrebowordpresscom20151222midterm-project-report)
    - [10.11 Week 9: [Use Cases and Risk Management](https://strebo.wordpress.com/2016/04/10/semester-ii-use-cases-and-risk-management/)](#1011-week-9-use-cases-and-risk-managementhttpsstrebowordpresscom20160410semester-ii-use-cases-and-risk-management)
    - [10.12 Week 10: [Function Points](https://strebo.wordpress.com/2016/04/18/function-points/)](#1012-week-10-function-pointshttpsstrebowordpresscom20160418function-points)
    - [10.13 Week 11: [Unit Testing](https://strebo.wordpress.com/2016/04/24/unit-testing/)](#1013-week-11-unit-testinghttpsstrebowordpresscom20160424unit-testing)
    - [10.14 Week 12: [Refactoring](https://strebo.wordpress.com/2016/05/01/refactoring/)](#1014-week-12-refactoringhttpsstrebowordpresscom20160501refactoring)
    - [10.15 Week 13: [Design Pattern](https://strebo.wordpress.com/2016/05/08/design-pattern/)](#1015-week-13-design-patternhttpsstrebowordpresscom20160508design-pattern)
    - [10.16 Week 14: [Test Coverage](https://strebo.wordpress.com/2016/05/22/test-coverage/)](#1016-week-14-test-coveragehttpsstrebowordpresscom20160522test-coverage)
    - [10.17 Week 15: [Metrics](https://strebo.wordpress.com/2016/05/22/metrics/)](#1017-week-15-metricshttpsstrebowordpresscom20160522metrics)
    - [10.18 Week 16: [Auto Deployment](https://strebo.wordpress.com/2016/06/03/auto-depolyment/)](#1018-week-16-auto-deploymenthttpsstrebowordpresscom20160603auto-depolyment)
    - [10.19 Week 17: [Installation](https://strebo.wordpress.com/2016/06/09/installation/)](#1019-week-17-installationhttpsstrebowordpresscom20160609installation)
    - [10.20 [Final Project Report](https://strebo.wordpress.com/2016/06/14/final/)](#1020-final-project-reporthttpsstrebowordpresscom20160614final)
  - [11. [Blog as PDF](https://github.com/strebo/strebo/blob/master/documentation/Blog%20%E2%80%93%20strebo.pdf)](#11-blog-as-pdfhttpsgithubcomstrebostreboblobmasterdocumentationblogstrebopdf)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->



## 1. Overall Use Case Diagram

![](http://fs5.directupload.net/images/160607/y6zjsr6z.png)  

## 2. Use Cases 
### 2.1 Semester 1:
#### 2.1.1 [Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks)
#### 2.1.2 [Show item in a detail view](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-item-in-a-detail-view)
#### 2.1.3 [Show items as feed](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-as-feed)
#### 2.1.4 [Show items by social networks as decks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-by--social-networks-as-decks)
#### 2.1.5 [Show Trends of Supported Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-of-Supported-Networks)
#### 2.1.6 [Switch between different Views](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Switch-between-different-Views)
### 2.2 Semester 2:  
#### 2.2.1 [Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks)
#### 2.2.2 [Search for Topics and hashtags](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Search-for-Topics-and-Hashtags)
#### 2.2.3 [Show Newsfeed of your Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Newsfeed-of-your-Networks)
#### 2.2.4 [Drag'n'Drop the deck view items](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Drag'n'Drop-the-deck-view-items)
#### 2.2.5 [Show Trends depending on Areas/Countries](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-depending-on-Areas-Countries)
#### 2.2.6 [Connect to the Supported Social Network Accounts](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-Supported-Social-Media-Network-Accounts)

## 3. [Software Requirements Specification](https://github.com/strebo/strebo/wiki/Software-Requirements-Specification)  

## 4. Testing
### 4.1 [Test Plan](https://github.com/strebo/strebo/wiki/Test-Document)
### 4.2 [Feature Files On GitHub](https://github.com/strebo/strebo/tree/master/features)
### 4.3 [Unit Tests On GitHub](https://github.com/strebo/strebo/tree/master/tests)
### 4.4 [Travis CI: Test Log](https://travis-ci.org/strebo/strebo)
### 4.5 Lifecycle Management and Metrics
#### 4.5.1 [Code Climate](https://codeclimate.com/github/strebo/strebo)
#### 4.5.2 [Code Coverage On Code Climate](https://codeclimate.com/github/strebo/strebo/coverage)
#### 4.5.3 [SonarQube](http://193.196.7.25/overview?id=5357)
#### 4.5.4 [Metric Analysis](https://github.com/strebo/strebo/wiki/Metrics)

## 5. Project Plan

### 5.1 Gantt Chart
[As PDF](https://github.com/strebo/strebo/blob/master/documentation/GanttComplete.pdf)  

[As MS Project](https://github.com/strebo/strebo/blob/master/documentation/GanttComplete.mpp)

### 5.2 [Jira Sprints](http://jira.it.dh-karlsruhe.de:8080/secure/RapidBoard.jspa?rapidView=9&view=reporting&chart=burndownChart&sprint=199&estimate=field_timeestimate)
#### 5.2.1 Sprint 5
![](https://raw.githubusercontent.com/strebo/strebo/e7c22786bfe106bcc83d02c422a4b9c7c0cb766d/documentation/sprint2.PNG)
#### 5.2.2 Sprint 8
![](https://raw.githubusercontent.com/strebo/strebo/e7c22786bfe106bcc83d02c422a4b9c7c0cb766d/documentation/sprint1.PNG)
#### 5.2.3 Sprint 11
![](https://github.com/strebo/strebo/blob/master/documentation/sprint11.PNG)
### 5.3 [Function Point and Use Case Effort Estimation](https://github.com/strebo/strebo/wiki/Function-Point-and-Use-Case-Effort-Estimation) 
### 5.4 [Function Points – Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table)
### 5.5 Time Spending Report (Member Breakdown)

[As Word Online Document (The Final Paper)](https://1drv.ms/w/s!AktnWDhNa6JJhp4NhJDLZpw-nYBPqw)

[As Excel Sheet](https://github.com/strebo/strebo/blob/master/documentation/TimeSheet.xlsx)  

[As PDF](https://github.com/strebo/strebo/blob/master/documentation/TimeSheet.pdf)

## 6. Ability to Execute
### 6.1 [Demo](http://strebo.net/)
### 6.2 [Installation](https://github.com/strebo/strebo/blob/master/README.md)
## 7. [Software Architecture Document](https://github.com/strebo/strebo/wiki/Software-Architecture-Document)
## 8. [Risk Management](https://1drv.ms/x/s!AktnWDhNa6JJhp4JGe4I_h0l_pyWrA)
## 9. [Presentation](https://1drv.ms/p/s!AktnWDhNa6JJhpsFQ5tFQf8hU9JK1w)
[Midterm Presentation](https://drive.google.com/file/d/0ByG2oZ8OAF4od01pS1NxMEVUcGc/view)

[Final Presentation](https://1drv.ms/p/s!AktnWDhNa6JJhpsFQ5tFQf8hU9JK1w)
## 10. Blog Entries
### 10.1 [Vision](https://strebo.wordpress.com/2015/09/29/vision/)
### 10.2 Week 1: [Team Roles and Technologies](https://strebo.wordpress.com/2015/10/05/team-roles/)
### 10.3 Week 2: [Software Requirements Specification](https://strebo.wordpress.com/2015/10/18/software-requirements-specification/)
### 10.4 Week 3: [Use Case Specifications](https://strebo.wordpress.com/2015/10/25/use-case-specications/)
### 10.5 Week 4: [Gherkin: feature files](https://strebo.wordpress.com/2015/11/02/behat-feature-files/)
### 10.6 Week 5: [UML Class Diagram](https://strebo.wordpress.com/2015/11/08/uml-class-diagram/)
### 10.7 Week 6: [Software Architecture Document](https://strebo.wordpress.com/2015/11/16/software-architecture-document/)
### 10.8 Week 7: [Jira](https://strebo.wordpress.com/2015/11/23/jira/)
### 10.9 Week 8: [Gantt Chart](https://strebo.wordpress.com/2015/11/29/gant-chart/)
### 10.10 [Midterm Project Report](https://strebo.wordpress.com/2015/12/22/midterm-project-report/)
### 10.11 Week 9: [Use Cases and Risk Management](https://strebo.wordpress.com/2016/04/10/semester-ii-use-cases-and-risk-management/)
### 10.12 Week 10: [Function Points](https://strebo.wordpress.com/2016/04/18/function-points/)
### 10.13 Week 11: [Unit Testing](https://strebo.wordpress.com/2016/04/24/unit-testing/)
### 10.14 Week 12: [Refactoring](https://strebo.wordpress.com/2016/05/01/refactoring/)
### 10.15 Week 13: [Design Pattern](https://strebo.wordpress.com/2016/05/08/design-pattern/)
### 10.16 Week 14: [Test Coverage](https://strebo.wordpress.com/2016/05/22/test-coverage/)
### 10.17 Week 15: [Metrics](https://strebo.wordpress.com/2016/05/22/metrics/)
### 10.18 Week 16: [Auto Deployment](https://strebo.wordpress.com/2016/06/03/auto-depolyment/)
### 10.19 Week 17: [Installation](https://strebo.wordpress.com/2016/06/09/installation/)
### 10.20 [Final Project Report](https://strebo.wordpress.com/2016/06/14/final/)
## 11. [Blog as PDF](https://github.com/strebo/strebo/blob/master/documentation/Blog%20%E2%80%93%20strebo.pdf)