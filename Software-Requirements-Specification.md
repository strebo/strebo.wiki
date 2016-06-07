![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
**Software Requirements Specification**  
**Version 1.3**  
# Software Requirements Specification  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose)
  - [1.2 Scope](#12-scope)
  - [1.3 Definitions, Acronyms and Abbreviations](#13-definitions-acronyms-and-abbreviations)
  - [1.4 References](#14-references)
  - [1.5 Overview](#15-overview)
- [2. Overall Description](#2-overall-description)
- [3. Specific Requirements](#3-specific-requirements)
  - [3.1 Functionality](#31-functionality)
    - [3.1.1 Trend Board](#311-trend-board)
    - [3.1.2 Personal Dashboard](#312-personal-dashboard)
    - [3.1.3 Search for Topics and Hashtags](#313-search-for-topics-and-hashtags)
    - [3.1.4 Connect to supported Social Media Network Accounts](#314-connect-to-supported-social-media-network-accounts)
    - [3.1.5 Connect to Supported Social Networks](#315-connect-to-supported-social-networks)
    - [3.1.6 Views](#316-views)
    - [3.1.7 Statistics](#317-statistics)
  - [3.2 Usability](#32-usability)
  - [3.3 Reliability](#33-reliability)
    - [3.3.1 Availability](#331-availability)
    - [3.3.2 Mean Time Between Failures](#332-mean-time-between-failures)
    - [3.3.3 Mean Time To Repair](#333-mean-time-to-repair)
    - [3.3.4 Accuracy](#334-accuracy)
    - [3.3.5 Bugs](#335-bugs)
  - [3.4 Performance](#34-performance)
    - [3.4.1 Response Time](#341-response-time)
    - [3.4.2 Throughput](#342-throughput)
    - [3.4.3 Capacity](#343-capacity)
    - [3.4.4 Degradation Modes](#344-degradation-modes)
    - [3.4.5 Resource Utilization](#345-resource-utilization)
  - [3.5 Supportability](#35-supportability)
  - [3.6 Design Constrains](#36-design-constrains)
  - [3.7 On-line User Documentation and Help System Requirements](#37-on-line-user-documentation-and-help-system-requirements)
  - [3.8 Purchase Components](#38-purchase-components)
  - [3.9 Interfaces](#39-interfaces)
    - [3.9.1 User Interfaces](#391-user-interfaces)
    - [3.9.2 Hardware Interfaces](#392-hardware-interfaces)
    - [3.9.3 Software Interfaces](#393-software-interfaces)
    - [3.9.4 Communications Interfaces](#394-communications-interfaces)
  - [3.10 Licensing Requirements](#310-licensing-requirements)
  - [3.11  Legal, Copyright, and Other Notes](#311--legal-copyright-and-other-notes)
  - [3.12 Applicable Standards](#312-applicable-standards)
- [4. Supporting Information](#4-supporting-information)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Introduction  
### 1.1 Purpose  
This SRS describes the specifications for the social trend board – strebo. The document will provide an overview over the „Use Case Diagram“ and explains the used technologies.

### 1.2 Scope  
strebo is a web-based application that combines the trends of various social media networks on one single page. Furthermore the user will be able to connect it's own social media accounts to get access to a personal dashboard, to view it's personally relevant content.

### 1.3 Definitions, Acronyms and Abbreviations  
strebo
* social trend board  
  
Social Media Network
* also Social Network or Network
* plural: Social Media Networks
* A virtual community where people can create, share or exchange information, ideas and pictures/videos with others



### 1.4 References  
[Overview](https://github.com/strebo/strebo/wiki)
[Wordpress](https://strebo.wordpress.com/)  
[GitHub](https://github.com/strebo/strebo)  
[strebo](http://www.strebo.net/)  
[Scrum Board](http://jira.it.dh-karlsruhe.de:8080/secure/RapidBoard.jspa?rapidView=9&projectKey=STREB&view=planning.nodetail)  
[Gantt Chart](https://github.com/strebo/strebo/blob/master/documentation/Strebo_GanttChart.pdf)

### 1.5 Overview  
First, this document will provide an overall description. After that the requirements will be specified and at the end there will be supporting information.

## 2. Overall Description  
Strebo is a web based application for showing trends of all the supported social networks and aims to reduce the complexity of staying up to date on ones social networks.  
To achieve this goal, strebo provides a clear and uniform way to get all the important news of the single networks and give the user the abilities to interact with all of them at once.
For example the user is able to search in all of the supported networks for posts specified by entered keywords.  
  
One of the two main functions of strebo is the trend board. The trend board gives the user an overview of what actually is going on in the single networks. The other main function of strebo is the personal dash board. After an successful login procedure to the social networks of the user, all the newsfeeds of the users networks get embedded in his personal dashboard.
The following picture provides an overview of the different Use-Cases that display the possible functions of strebo.  

The following picture provides an overview of the different Use-Cases that display the possible functions of strebo.

![](https://github.com/strebo/strebo/blob/master/documentation/Overall%20Use%20Case%20Diagram.png)  

### 2.1 Environmental Setup

Our application is web-based, so on client side, technologies like HTML5, CSS3 and JavaScript are used. Some Frameworks like jQuery will help us here and for example AngularJS for MVC purposes. On serverside we use a PHP application which is hosted on an 1&1 web server. The communication between serverside and clientside will be achieved with WebSockets. To get information from social media platforms we use several APIs, for example the Twitter API or Facebook API. The support of APIs and their functions are very different, so the integration of these APIs will be also very different and maybe it is also necessary to scrape data from websites. In addition we use a little node.js authentication server.

![](http://fs5.directupload.net/images/160607/hlibvxtq.png)

### 2.2 Deployment Diagram
You will get a rough overview about our build and deployment process (it’s the same since we use PHP) in the following flow chart:

![](https://strebo.files.wordpress.com/2016/06/blank-flowchart-new-page.png?w=1122)

It all begins with a GitHub Push / Pull Request which triggers Travis CI to execute the build and deployment process and Code Climate to create a Quality Report. This happens via Webhooks. Then Travis CI creates a Test Report and send it to Code Climate, so it will be informed about our Code Coverage. For SonarQube there will be created a Quality Report. After that our PHPUnit tests will be executed. Depending on the success there is a jira connection which creates a ticket (in case of a fail) or the deployment process on the server will be started. The server pulls from GitHub, updates the dependencies and then restart the servers. If an error occures while execution, the server restarts automatically after 10 seconds. So strebo.net is nearly always available.

travis.yml: https://github.com/strebo/strebo/blob/master/.travis.yml

Start Scripts to make auto deployment possible:

https://github.com/strebo/strebo/blob/master/start.sh

https://github.com/strebo/strebo/blob/master/serverstart.sh

https://github.com/strebo/strebo/blob/master/nserverstart.sh

Here you see what happens if a build process fails. There will be automatically created a jira ticket:

![](https://strebo.files.wordpress.com/2016/06/travis-error.png?w=1122)

Bash Script which informs Jira:
https://github.com/strebo/strebo/blob/master/.send_ticket.sh

## 3. Specific Requirements  
strebo requires a modern web browser for full functionality. In addition there are strong dependencies to several APIs. To get information from social media platforms we use APIs like the Twitter API or Facebook API. The support of APIs and their functions are very different, so the integration of these APIs will be also very different and maybe it is also necessary to scrape data from websites.

### 3.1 Functionality  
The diagram under „2. Overall Description“ provides an overview over all Use Cases that are possible. Here they will be explained.

#### 3.1.1 Trend Board  
The Trend Board is one main function that is provided by strebo, accessible by everyone. The following features are planned:
* Show trends of supported networks
  * Recent posts and upcoming trends of the networks supported by strebo
  * More information about this use case can be found at [UC-1](https://github.com/strebo/strebo/wiki/UC-1).
* Show trends depending on specified factors
  * e.g. age of the content creators, gender, ...
* Show trends depending on areas/countries
  * Trends displayed by country: England tweets about topic a, Germany about topic b
* Show world map with live posting activities
  * Red dots on a world map to indicate how many people post per minute/posts per minute --> many posts more dots!
  * possible feature: reference between posting activity and topics that are posted

#### 3.1.2 Personal Dashboard  
The Personal Dashboard is only available after the user connects to one ore more supported Social Networks, as listed under 3.1.5. It is meant to display the following things:  
  
* Show Newsfeed of your networks
  * Display the recent posts from the connected Social Networks

#### 3.1.3 Search for Topics and Hashtags  
Search for specific posts and news in the supported Social Networks. Does not require the user to be connected with Social Media Networks.

#### 3.1.4 Connect to supported Social Media Network Accounts  
Provides the functionality to connect to the supported Social Media Networks. This function uses the use case „Connect to Supported Social Networks“.
There will be one icon per Social Network to display which Networks are currently connected. These icons will also open a pop-up window where the user can provide his/her user credentials for connecting to the Social Media Network.
Required to be able to access the Personal Dashboard.
More information about this use case can be found at [UC-2](https://github.com/strebo/strebo/wiki/UC-2).

#### 3.1.5 Connect to Supported Social Networks  
This function uses the different APIs provided by the Social Media Networks. 
After strebo is connected via the APIs, the Trend Board uses the gathered information from the Networks to display them. The connection to the APIs is also used to grant the users the ability to connect to their own Social Media accounts. 
The following Social Media Networks are planned:  
  
* Connect to YouTube
* Connect to Twitter
* Connect to Instagram
* Connect to Tumblr
* Connect to Facebook
* Connect to SoundCloud
* Connect to other Social Networks  
  
The use case "Connect to other Social Networks" is a placeholder for more Social Networks that might be supported in the future.

#### 3.1.6 Views  
There will be different Views available. With "View" is meant how the recent trends and posts are displayed on the screen.  
The user will be able to change between the provided Views.  
The following features are planned for the Views:
* [Switch between different Views](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Switch-between-different-Views)
  * The user will be able to switch between the different available Views
* [Show item in a detail view](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-item-in-a-detail-view)
  * There will be a detail view when you click on a single post
  * Shows all available information about the post
* [Show items as feed (Feed-View)](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-as-feed)
  * the Feed-View displays all posts from all Networks on one page
  * either shuffled or sorted (eg. by time, likes, ...)
* [Show items by social networks as decks (Deck-View)](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-by--social-networks-as-decks)
  * Each network has its own "Deck" to display the posts
* Drag'n'Drop the deck view items
  * the possibility for the user to arrange the decks

#### 3.1.7 Statistics
* Show general strebo statistics
  * eg. users per day
* Show Personal Recommendations
  * Suggested posts according to likes and own posts
* Show Statistics about Trends etc.
  * Statistics like number of tweets with a specific hashtag in the last 30 minutes, topics that are talked about for over 48 hours
* Show Personal Statistics
  * Statistics like posts per hour

### 3.2 Usability  
strebo aims to be easy understandable, so that there is only a small demand for a tutorial.  
The trend board is going to update automatically, either after a specified period of time or after the happening of a specific event, namely a new hashtag starts to be trendy.  
The login function, which allows users to connect to different Social Media Platforms, will take the user very few moments to enter his or her login-information. After that strebo will automatically take the latest posts and display them in the personal dashboard.

### 3.3 Reliability  
#### 3.3.1 Availability  
It is very likely that strebo will be available 24 hours a day (server issues can happen, so we can't guarantee that), so the users are able to use it whenever they like to do so!  

#### 3.3.2 Mean Time Between Failures  
to be determined  

#### 3.3.3 Mean Time To Repair  
The mean time to repair depends on the reason for the failure and the time it occurs.  
If the failure was caused by an update it will take roughly an hour to deploy an earlier version.  
If the failure was caused by a server crash or due to the unavailability of one or more APIs, the mean time to repair depends on how fast the providers are able to restore their systems.  

#### 3.3.4 Accuracy  
There will be several test types to ensure that strebo is working as intended to provide a high accuracy.  
#### 3.3.5 Bugs  
There are several types of bugs, that are categorized here.  
  
**Minor Bug**  
* A minor bug has no influence on the functions of strebo, but it can cause the system to be slightly slower, what might be noticeable in longer loading time.  

**Significant Bug**  
* A significant bug has influence on the usability of strebo. This means that the users are not able to access the full functionality of strebo.  

**Critical Bug**  
* A critical bug causes the program to be terminated. strebo will not be available until the bug is fixed.  


### 3.4 Performance  
#### 3.4.1 Response Time  
We aim to hold the response time as low as possible but we are not yet able to give exact numbers, as strebo is not running yet.

#### 3.4.2 Throughput  
to be determined

#### 3.4.3 Capacity  
The maximum capacity of strebo is limited by the amount of ram that the server provides. The exact numbers are to be determined.

#### 3.4.4 Degradation Modes  
In case that the system has been degraded, strebo will not be able to provide full functionality but at least the trend board has to work.

#### 3.4.5 Resource Utilization  
We are going to use a server from 1&1 with 1GB of ram.

### 3.5 Supportability  
In building strebo we will stick to coding standards and naming conventions for php. This will enhance the code and makes it easier to find bugs and keep the system running.

### 3.6 Design Constrains  
to be determined

### 3.7 On-line User Documentation and Help System Requirements  
to be determined

### 3.8 Purchase Components  
not applicable

### 3.9 Interfaces  
#### 3.9.1 User Interfaces  
strebo will implement the functionality of a personal dashboard. To get access to this dashboard a user can use the different login interfaces available through the bottom bar of the website.  
The login functions are provided through the APIs from the Social Media Platforms, that are described under 3.9.3 Software Interfaces.

#### 3.9.2 Hardware Interfaces  
not applicable

#### 3.9.3 Software Interfaces  
strebo is going to interact with the different APIs that are provided by the different Social Media Platforms. 
The different APIs from the following Social Media Platforms are going to be used:  
* Facebook
* Twitter
* Instagram
* Youtube
* tumblr
  
More information about the APIs are going to be added as soon as we start developing with them.

#### 3.9.4 Communications Interfaces
to be determined

### 3.10 Licensing Requirements
to be determined

### 3.11  Legal, Copyright, and Other Notes
o be determined

### 3.12 Applicable Standards
We will stick to coding standards for php. References will be provided here soon.

## 4. Supporting Information
to be determined