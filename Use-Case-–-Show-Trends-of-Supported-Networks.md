![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Show Trends of Supported Networks**  
**Version 1.0**  
# Use Case Specification: Show Trends of Supported Networks  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Show Trends of Suported Networks](#1-show-trends-of-suported-networks)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
  - [3.1 Internet access](#31-internet-access)
  - [3.2 Availability of the social networks](#32-availability-of-the-social-networks)
  - [3.3 Functions of the APIs](#33-functions-of-the-apis)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
  - [5.1 Showing the trend board](#51-showing-the-trend-board)
  - [5.2 Showing falure message](#52-showing-falure-message)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Show Trends of Suported Networks
### 1.1 Brief Description
Show trends of supported networks is an important Use-Case, because it serve one of the main functions of strebo.  
This Use-Case is the main function of the trend board and it gives the user the possibility to see the trends of all the aviable social networks by using the different specific APIs.
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by opening the trend board by either pressing the button or by opening strebo in his browser. A mockup of the said button as well as of the website containing the trend board can be found in figure 2.1.1.  
This interaction is the trigger for the system to connect to the single supported networks by using the specific APIs. This procedure does not need any credentials of the user.  
After the successful connection process, the system automatically searches for the trending contents based on the single APIs and networks. The found posts, tweets etc. will then be embedded in to the trend board and so be made available for the user to look at.
The graphical description of this use case can be found in figure 2.1.2  
  
![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Trends_of_Supported_Networks_Mockup_Trend_Board.png)  
Figure 2.1.1  

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Trends_of_Supported_Networks_Activity_Diagram.png)  
Figure 2.1.2
  
![Feature File](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Trends_of_Supported_Networks_feature_screenshot.PNG)  

[Link To Feature File](https://github.com/strebo/strebo/blob/master/features/Show_Items_By_Social_Networks_As_Decks.feature)
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
### 3.1 Internet access  
Without access to the internet it is not possible for the system to interact with the social networks. So there is now way to get the trending content.
### 3.2 Availability of the social networks
If one or more of the social networks are temporarily not available, the content of these networks can not be embedded in the trend board.  
### 3.3 Functions of the APIs
The single APIs of the different social networks have to enable the possibility of searching for trending content of posts, tweets etc.  
## 4. Preconditions
There are no preconditions for this use case. It can be performed at any state of the application.  
## 5. Postconditions
### 5.1 Showing the trend board
After this use case the system is showing the user the trend board with the found trending posts of the single social networks.  
### 5.2 Showing falure message
If an error occurred within the process of the use case, depending of the occurrence error the social network or the server shows the user a message with information about the occurred error.
The process then is interrupted and has to be started again.  
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EQ | ~15 | 1 | - | Low |
| ILF | ~5 | - | 2 to 5 | Low |

The EQ ist executed by the system as it collects the trends of the social networks.  
The DETs for the this are the posts collected.  
There is one FTR per Network (the data that is collected comes as one).

![](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_Trends_of_Supported_Networks_Domain_Characteristic_Table.PNG)  
This results in 10.1 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).