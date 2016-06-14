![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Search for Topics and Hashtags**  
**Version 1.0**  
# Use Case Specification: Search for Topics and Hashtags  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [1. Search for Topics and Hashtags](#1-search-for-topics-and-hashtags)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
  - [3.1 Internet Access](#31-internet-access)
  - [3.2 Avaialability of the social networks](#32-avaialability-of-the-social-networks)
  - [3.3 Functions of the APIs](#34-functions-of-the-apis)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## 1. Search for Topics and Hashtags
### 1.1 Brief Description
Searching for Topics and Hashtags gives the user the ability to search for information and posts about any topic, trend or hashtag. The retrieved posts will be displayed for the user in the different strebo views (deck view, feed view, detail view).

## 2. Flow of Events
### 2.1 Basic Flow
The User starts the flow by klicking on the search icon. This action opens a search field where the User enters the hastag or topic of like. By pressing Enter the User triggers the system to perform search requests containing the Users input to all the single Social Networks. Afterwards the Responses get transformed and are shown as search result to the User.  

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Search_for_topics_and_hashtags_Mockup.png)  
Figure 2.1.1

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Search_for_topics_and_hashtags_Activity_Diagram.png)  
Figure 2.1.2
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
### 3.1 Internet Access
Without access to the internet it is not possible for the system to interact with the social networks.  
### 3.2 Avaialability of the social networks
If a social network is temporarily not available, the user can't search for topics and hastags in it.  
### 3.3 Functions of the APIs
The single APIs of the different social networks have to enable the possibility to send search querys.  
## 4. Preconditions
There are no precondition but the user has to be on the loaded website. The he has the possibility to click on the search button and type in the search query.
## 5. Postconditions
After the execution the application shows the user the relevant posts to a specific topic.
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EQ | ~15 | 1 | - | Low |
| ILF | ~5 | - | 2 to 5 | Low |

The user searching is the EQ, which is then executed by the system as it collects the posts matching the search criteria.  
The DETs for the this are the posts collected per network.  
There is one FTR per Network (the data that is collected comes as one).

![](https://github.com/strebo/strebo/blob/master/documentation/UC-Search_for_topics_and_hashtags_Domain_Characteristic_Table.PNG)  
This results in 10.1 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).