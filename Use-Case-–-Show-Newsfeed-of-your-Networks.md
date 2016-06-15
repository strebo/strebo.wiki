![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Show Newsfeed of your Networks**  
**Version 1.1**  
# Use Case Specification: Show Newsfeed of your Networks  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Show Newsfeed of your Networks](#1-show-newsfeed-of-your-networks)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
  - [5.1 Showing blank screen at Personal Board](#51-showing-blank-screen-at-personal-board)
  - [5.2 Showing Personal Newsfeed](#52-showing-personal-newsfeed)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Show Newsfeed of your Networks
### 1.1 Brief Description
Show Newsfeed of your Networks gives the user the ability to view personal posts and newsfeed on strebo.

## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by clicking on the login button for one Social Network. This interaction for the system to open a login screen for the specified Network. When the user enters his login credentials, the system will connect to the Social Network, get the users Newsfeed and displays it on the users Personal Board.

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Trends_of_Supported_Networks_Mockup_Trend_Board.png)  
Figure 2.1.1

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Newsfeed_of_your_Networks_Activity_Diagram.png)  
Figure 2.1.2
  
### 2.2 Alternative Flows
The user is allready connected to one or more Social Networks on strebo. He can access his own Newsfeed by clicking on his Personal Board.  
## 3. Special Requirements
The Social Networks need to provide an API for loging in and for retrieving personal posts.
## 4. Preconditions
The user needs an account for the Network he wants to connect to.
## 5. Postconditions
### 5.1 Showing blank screen at Personal Board
If the User is not logged in to at least one Social Network, the Personal Board only shows a blank screen without posts
### 5.2 Showing Personal Newsfeed
If the User is logged in to one or more Social Networks, the Personal Board shows the Users Private Feed of all the Social Networks he is logged in.
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EQ | ~15 | 1 | - | Low |
| ILF | 15 | 1 | - | Low |

![](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Newsfeed_of_your%20Networks_Domain_Characteristic_Table.PNG)  
This results in 10.1 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).