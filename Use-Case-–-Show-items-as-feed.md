![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Show items as feed**  
**Version 1.1**  
# Use Case Specification: Show items as feed  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Show items as feed](#1-show-items-as-feed)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Show items as feed
### 1.1 Brief Description
Show items as feed enables the user to consume the contents of the social networks in a modern and clear way. It provides the possibility to get content of different social networks by relevance at a glance.

## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by pressing the button in the upper right corner. A mockup of the said button as well as of the website containing the trend board in the feed view can be found in figure 2.1.1.  
This interaction is the trigger for the system to sort the received items of the networks and to create the feed with all trending postings.
The graphical description of this use case can be found in figure 2.1.2  
  
![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_items_as_feed_Mockup.png)  
Figure 2.1.1  

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_items_as_feed_Activity_Diagram.png)  
Figure 2.1.2

![Feature File](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_items_as_feed_feature_screenshot.png)  
[Link To Feature File](https://github.com/strebo/strebo/blob/master/features/Show_Items_As_Feed.feature)
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
(n/a)
## 4. Preconditions
The application already has to be connected to the single social networks and has got the trends of the single networks.  
## 5. Postconditions
After this use case the system is showing the user the trend board in the feed view.  
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EO | ~136 | 1 | - | Average |
| ILF | ~5 | - | 2 to 5 | Low |

The DETs for the EO is the amount of posts shown in the feed view.
The DETs for the ILF is ~5, as all posts from one network are collected at the same time and then send to the frontend (there are ~5 networks connected).


![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/UC-Show_items_as_feed_Domain_Characteristic_Table.PNG)  
This results in 12.12 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).