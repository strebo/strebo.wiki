![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)
**Software Requirements Specification**  
**Version 1.4**  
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
    - [3.1.5 Connect to the Supported Social Networks](#315-connect-to-the-supported-social-networks)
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

### 1.5 Overview  
First, this document will provide an overall description. After that the requirements will be specified and at the end there will be supporting information.

## 2. Overall Description  
Strebo is a web based application for showing trends of all the supported social networks and aims to reduce the complexity of staying up to date on ones social networks.  
To achieve this goal, strebo provides a clear and uniform way to get all the important news of the single networks and give the user the abilities to interact with all of them at once.
For example the user is able to search in all of the supported networks for posts specified by entered keywords.  
  
One of the two main functions of strebo is the trend board. The trend board gives the user an overview of what actually is going on in the single networks. The other main function of strebo is the personal dash board. After an successful login procedure to the social networks of the user, all the newsfeeds of the users networks get embedded in his personal dashboard.

The following picture provides an overview of the different Use-Cases that display the possible functions of strebo.  

![](http://fs5.directupload.net/images/160607/y6zjsr6z.png)  

## 3. Specific Requirements  
strebo requires a modern web browser for full functionality. In addition there are strong dependencies to several APIs. To get information from social media platforms we use APIs like the Twitter API or Facebook API. The support of APIs and their functions are very different, so the integration of these APIs will be also very different and maybe it is also necessary to scrape data from websites.

### 3.1 Functionality  
The diagram under „Overall Description“ provides an overview over all Use Cases that are thinkable. Here they will be explained.

#### 3.1.1 Trend Board  
The Trend Board is one main function that is provided by strebo, accessible by everyone. The following features are planned:
* **Show trends of supported networks**
  * Show recent posts and upcoming trends of the networks supported by strebo
  * More information about this use case can be found at [Use Case Document for Show Trends of Supported Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-of-Supported-Networks).
* **Show trends depending on areas/countries**
  * Show what posts and trends are relevant at a specific location for example Germany, USA or Worldwide
  * More information about this use case can be found at [Use Case Document for Show Trends depending on Areas / Countries](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Trends-depending-on-Areas-Countries).
* **Show world map with live posting activities**
  * Red dots on a world map to indicate how many people post per minute/posts per minute --> many posts more dots!
  * possible feature: reference between posting activity and topics that are posted

#### 3.1.2 Personal Dashboard  
The Personal Dashboard is only available after the user connects to one ore more supported Social Networks, as listed under 3.1.5. It is meant to display the following things:  
  
* **Show Newsfeed of your networks**
  * Display the recent posts from the connected Social Networks
  * More information about this use case can be found at [Use Case Document for Show Newsfeed of your Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-Newsfeed-of-your-Networks).



#### 3.1.3 Search for Topics and Hashtags  
Search for specific posts and news in the supported Social Networks. Does not require the user to be connected with Social Media Networks.
More information about this use case can be found at [Use Case Document for Search for Topics and Hashtags](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Search-for-Topics-and-Hashtags).

#### 3.1.4 Connect to supported Social Media Network Accounts  
Provides the functionality to connect to the supported Social Media Networks. This function uses the use case „Connect to Supported Social Networks“.
There will be one icon per Social Network to display which Networks are currently connected. These icons will also open a pop-up window where the user can provide his/her user credentials for connecting to the Social Media Network.
Required to be able to access the Personal Dashboard.
More information about this use case can be found at [Use Case Document for Connect to Supported Social Media Network Accounts](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-Supported-Social-Media-Network-Accounts).

#### 3.1.5 Connect to the Supported Social Networks  
This function uses the different APIs provided by the Social Media Networks. 
After strebo is connected via the APIs, the Trend Board uses the gathered information from the Networks to display them. The connection to the APIs is also used to grant the users the ability to connect to their own Social Media accounts. 
The following Social Media Networks are possible:  
  
* Connect to YouTube
* Connect to Twitter
* Connect to Instagram
* Connect to Tumblr
* Connect to Facebook
* Connect to SoundCloud
* Connect to 9gag
* Connect to 4chan
* Connect to Bing News

More information about this use case can be found at [Use Case Document for Connect to the Supported Social Networks](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Connect-to-the-Supported-Social-Networks).

**Note:** Since these Use Cases are very similiar, we only have a single Use Case Document for. But because of the very different API possibilities, every single network should be seen as it's own Use Case.
  
#### 3.1.6 Views  
There will be different Views available. With "View" is meant how the recent trends and posts are displayed on the screen.  
The user will be able to change between the provided Views.  

The following features are planned for the Views:
* [Switch between different Views](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Switch-between-different-Views)
  * The user will be able to switch between the different available Views
* [Show item in a detail view](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-item-in-a-detail-view)
  * There will be a detail view when you click on a single post
  * Shows all available information about a single post
* [Show items as feed (Feed-View)](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-as-feed)
  * the Feed-View displays all posts from all Networks on one page
  * either shuffled or sorted (eg. by time, likes, ...)
* [Show items by social networks as decks (Deck-View)](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Show-items-by--social-networks-as-decks)
  * Each network has its own 'Deck' to display the posts
  * the possibility for the user to arrange the decks
  * You can drag'n'drop the networks in an arrangement that highlights your favorite networks. Because of it's complexity it's an own Use Case: [Drag'n'Drop the deck view items](https://github.com/strebo/strebo/wiki/Use-Case-%E2%80%93-Drag'n'Drop-the-deck-view-items)

#### 3.1.7 Statistics
* Show general strebo statistics
  * eg. users per day
* Show Personal Recommendations
  * Suggested posts according to page likes and own posts
* Show Statistics about Trends and Hashtags
  * Statistics like number of tweets with a specific hashtag in the last 30 minutes, topics that are talked about for over 48 hours
* Show Personal Statistics
  * Statistics of your own account

### 3.2 Usability  
strebo aims to be easy understandable, so that there is only a small demand for a tutorial.  
The trend board is going to update automatically, either after a specified period of time or after the happening of a specific event, namely a new hashtag starts to be trendy.  
The login function, which allows users to connect to different Social Media Platforms, will take the user very few moments to enter his or her login-information. After that strebo will automatically take the latest posts and display them in the personal dashboard.

### 3.3 Reliability  
#### 3.3.1 Availability  
It is very likely that strebo will be available 24 hours a day (server issues can happen, so we can't guarantee that), so the users are able to use it whenever they like to do so! To higher the availability we already implemented an automatic server restart in case of any server error. 

#### 3.3.2 Mean Time Between Failures  
Since we only deploy in case of a successful build there should be no failures. If there is a server error / failure while the server is running, it will be restarted after 10 seconds.

#### 3.3.3 Mean Time To Repair  
The mean time to repair depends on the reason for the failure and the time it occurs.  
If the failure was caused by an update it will take roughly an hour to deploy an earlier version.  
If the failure was caused by a server crash or due to the unavailability of one or more APIs, the mean time to repair depends on how fast the providers are able to restore their systems.  

#### 3.3.4 Accuracy  
There will be several test types to ensure that strebo is working as intended to provide a high accuracy. 
 
#### 3.3.5 Bugs  
There are several types of bugs, that are categorized here.  
  
**Minor Bug**  
A minor bug has no influence on the functions of strebo, but it can cause the system to be slightly slower, what might be noticeable in longer loading time.  

**Significant Bug**  
A significant bug has influence on the usability of strebo. This means that the users are not able to access the full functionality of strebo.  

**Critical Bug**  
A critical bug causes the program to be terminated. strebo will not be available until the bug is fixed.  

### 3.4 Performance  
#### 3.4.1 Response Time  
We aim to hold the response time as low as possible. So we cache the data we get from the social networks so we don't have to make requests everytime a user visits strebo.net. The personal board will take a while, because we have to make specific requests for the respective user.

#### 3.4.2 Throughput  
not applicable (n/a)

#### 3.4.3 Capacity  
The maximum capacity of strebo is limited by the amount of ram that the server provides. If many users request the personal board, there has to be many API requests, therefore this feature isn't that good with multiple connections (means slow performance).

#### 3.4.4 Degradation Modes  
In case that the system has been degraded, strebo will not be able to provide full functionality but at least the trend board has to work.

#### 3.4.5 Resource Utilization  
There is server from 1&1 is available with 1GB of ram.

### 3.5 Supportability  
In building strebo we will stick to coding standards and naming conventions for php. This will enhance the code and makes it easier to find bugs and keep the system running.

### 3.6 Design Constrains  
Since we want to build a single page web application, we are really flexible regarding to our design.
All information about our architecture can be found at our [Software Architecture Document](https://github.com/strebo/strebo/wiki/Software-Architecture-Document) 

### 3.7 On-line User Documentation and Help System Requirements  
strebo wants to be simple as possible, so the user doesn't need any documentation.
But for the best user experience we consider tooltips and similarities as a help system for our users.

### 3.8 Purchase Components  
not applicable (n/a)

### 3.9 Interfaces  
#### 3.9.1 User Interfaces  
The trend board will be available without any connections to social media accounts, but strebo will also implement the functionality of a personal dashboard. To get access to this dashboard a user can use the different login interfaces available through the bottom bar of the website.  
The login functions are provided through the APIs from the Social Media Platforms, that are described under 3.9.3 Software Interfaces.

#### 3.9.2 Hardware Interfaces  
not applicable (n/a)

#### 3.9.3 Software Interfaces  
strebo is going to interact with the different APIs that are provided by the different Social Media Platforms. 
The different APIs from the following Social Media Platforms are considered to be used:  
* YouTube: Public and Private Feed is available
* Twitter: Public Feed is available, Private Feed seems to be too complex (that's the reason why there is no Sign In With Twitter somewhere ;) )
* Instagram: Public and Private Feed WAS available, since June 2016 the API changed and there is no chance now to grab the public or private feed
* Tumblr: Not implemented yet
* Facebook: Private Feed is available
* SoundCloud: Public Feed is available
* 9gag: Public Feed is available
* 4chan: Public Feed is available
* Bing News: Public Feed is available

#### 3.9.4 Communications Interfaces
not applicable (n/a)

### 3.10 Licensing Requirements
not applicable (n/a)

### 3.11  Legal, Copyright, and Other Notes
Some networks don't allow to save any data in a database, so the data will be hold in runtime (in RAM).
In addition some network don't allow hundreds of thousands requests every day.  

### 3.12 Applicable Standards
We will stick to the PSR coding standards for php: [PSR Coding Standard](http://www.php-fig.org/psr/)

## 4. Supporting Information
not applicable (n/a)