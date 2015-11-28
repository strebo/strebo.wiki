![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Show items as feed**  
**Version 1.0**  
# Use-Case Specification: Show items as feed  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Show items as feed](#1-show-items-as-feed)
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

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Show items as feed
### 1.1 Brief Description
Show items as feed enables the user to consume the contents of the single social networks in an ordered and clear way.
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by pressing the button in the upper right corner. A mockup of the said button as well as of the website containing the trend board in the feed view can be found in figure 2.1.1.  
This interaction is the trigger for the system to sort the received items of the networks and to create a single view for every social network containing the accordingly items.
The graphical description of this use case can be found in figure 2.1.2  
  
![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-4_Mockup_Trend_Board.png)  
Figure 2.1.1  

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-4_Activity_Diagram.png)  
Figure 2.1.2
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
To be determined
## 4. Preconditions
The application already has to be connected to the single social networks and has got the trends of the single networks.  
## 5. Postconditions
After this use case the system is showing the user the trend board in the feed view.  
## 6. Extension Points
to be determined