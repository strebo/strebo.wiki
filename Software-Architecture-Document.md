![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Software Architecture Document**  
**Version 1.2**  
# Software Architecture Document

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [1. Introduction](#1-introduction)
  - [1.1 Purpose](#11-purpose)
  - [1.2 Scope](#12-scope)
  - [1.3 Definitions, Acronyms, and Abbreviations](#13-definitions-acronyms-and-abbreviations)
  - [1.4 References](#14-references)
  - [1.5 Overview](#15-overview)
- [2. Architectural Representation](#2-architectural-representation)
  - [2.1 Environmental Setup](#21-environmental-setup)
- [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
- [4. Use-Case View](#4-use-case-view)
- [5. Logical View](#5-logical-view)
  - [5.1 Overview](#51-overview)
  - [5.2 Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
    - [5.2.1 Model](#521-model)
    - [5.2.2 View](#522-view)
    - [5.2.3 Controller](#523-controller)
  - [5.3 Factory Pattern](#53-factory-pattern)
- [6. Process View](#6-process-view)
- [7. Deployment View](#7-deployment-view)
- [8. Implementation View](#8-implementation-view)
- [9. Data View](#9-data-view)
- [10. Size and Performance](#10-size-and-performance)
- [11. Quality](#11-quality)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

##  1. Introduction
  
### 1.1 Purpose
This document provides a comprehensive architectural overview of strebo, using a number of different architectural views to depict different aspects of the system. It is intended to capture and convey the significant architectural decisions which have been made on the system.
  
### 1.2 Scope
This document provides information about how the architecture of strebo is build. strebo is therefore influenced by the provided information.
  
### 1.3 Definitions, Acronyms, and Abbreviations
SAD
* Software Architecture Document

MVC
* Model View Controller
  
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
The rest of this document contains information about the used framework, and the architectural goals that shall be reached.
  
## 2. Architectural Representation

### 2.1 Environmental Setup

Our application is web-based, so on client side, technologies like HTML5, CSS3 and JavaScript are used. Some Frameworks like jQuery will help us here and for example AngularJS for MVC purposes. On serverside we use a PHP application which is hosted on an 1&1 web server. The communication between serverside and clientside will be achieved with WebSockets. To get information from social media platforms we use several APIs, for example the Twitter API or Facebook API. The support of APIs and their functions are very different, so the integration of these APIs will be also very different and maybe it is also necessary to scrape data from websites. In addition we use a little node.js authentication server.

![](http://fs5.directupload.net/images/160607/hlibvxtq.png)

strebo wants to follow the principles of MVC which is defined as:

> Model–view–controller (MVC) is a software architectural pattern for implementing user interfaces on computers.
> It divides a given software application into three interconnected parts, so as to separate
> internal representations of information from the ways that information is presented to or accepted from the user.

The advantage of an architecture like this is that it improves the general overview of your application, you can easily change, extend or reuse coding later.

## 3. Architectural Goals and Constraints

We use Google's AngularJS as our MVC framework in the project. This MVC enables us to create a really flexible client side single page web application which fits perfectly in our vision of strebo, the social trend board, and of showing real time trends.

Because of the requirement of real time capability and the fact we build a single page web application we decided to use a a client sided MVC framework. So we will provide only the data from our server that will be consumed by our client.

![](http://fs5.directupload.net/images/151112/rog2rn42.png)
  
## 4. Use-Case View
  
(n/a)
  
## 5. Logical View
  
### 5.1 Overview

**Client**

![Client](https://github.com/strebo/strebo/blob/master/documentation/MVC%20diagram.png?raw=true)

**Server**

![Server](https://github.com/strebo/strebo/blob/master/documentation/sad_server_diagram.jpg?raw=true)
  
### 5.2 Architecturally Significant Design Packages

#### 5.2.1 Model

The Model classes of our application are located on serverside. These PHP-Classes can be found below:
![](https://github.com/strebo/strebo/blob/master/documentation/sad_server_diagram.jpg?raw=true)

#### 5.2.2 View

The View components of our application are located on clientside and are build as AngularJS templates (views).

![](https://github.com/strebo/strebo/blob/master/documentation/View%20diagram.png?raw=true)

#### 5.2.3 Controller

The Controller part of our application is build with AngularJS. The contained classes can be found in the graphic below:
![](https://github.com/strebo/strebo/blob/master/documentation/MVC%20diagram.png?raw=true)

### 5.3 Factory Pattern

In our architecture we have implemented a factory pattern which is defined as:

> In class-based programming, the factory method pattern is a creational pattern that uses factory methods to deal with
> the
> problem of creating objects without having to specify the exact class of the object that will be created. This is done
> by creating objects by calling a factory method—either specified in an interface and implemented by child classes, or
> implemented in a base class and optionally overridden by derived classes—rather than by calling a constructor.

So we have added a ‘SocialNetworkFactory’ class. This one gets dynamically all available social network classes that are located in *Strebo/SocialNetworks*, creates instances of all of them and return these instances as array. In addition it is possible to create a specific social network instance. Before this class it was somehow handled by the ‘DataCollector’ class. But for modularization reasons, maintaining the overview and maybe for future use cases – it makes sense to outsource this task.

The following screenshot shows our old implementation of our Backend logic:

![](https://github.com/strebo/strebo/blob/master/documentation/strebo_uml.jpg?raw=true) 

After refactoring our code and implementing the Factory Pattern the class diagram looked like this (the new implementation), new classes are highlighted:

![](https://github.com/strebo/strebo/blob/master/documentation/strebo_uml_new.jpg?raw=true)

Code before – DataCollector.php: <a href="https://github.com/strebo/strebo/blob/b76fa858a0077cac43b1a8c88d16c5be671798c0/Strebo/DataCollector.php">Data Collector Old</a>

Code after – DataCollector.php:<a href="https://github.com/strebo/strebo/blob/935b2cd9c8712f5656c741f276ed2812ee1ab823/Strebo/DataCollector.php">Data Collector New</a>

Code – SocialNetworkFactory.php: <a href="https://github.com/strebo/strebo/blob/935b2cd9c8712f5656c741f276ed2812ee1ab823/Strebo/SocialNetworkFactory.php">Social Network Factory</a>

## 6. Process View

(n/a)
  
## 7. Deployment View

As you can see at the graphic of section 5.1 the model of our application is deployed on serverside. This part of our application includes the several classes which are necsessary to interact with the social networks and to be able to retrieve the requested data for further use.
For our project we use a vserver running ubuntu.

Our View and Controller parts are located on clientside. The Controller part of our application obtains the necessary data for the single Use Cases from the server, which afterwards will be displayed to the user through the users browser.

The connection between Server and Clients will be build by websockets.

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
  
## 8. Implementation View
  
(n/a)
  
## 9. Data View

At the moment it isn't necessary to persist data. Our core Use Cases only need real time data from social networks, so there is no need to save data. But it is possible that we will implement later some Use Cases that need, maybe we will add (perhaps only preventively) a database later on.
  
## 10. Size and Performance

(n/a)
  
## 11. Quality
  
(n/a)