![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Switch between different Views**  
**Version 1.1**  
# Use Case Specification: Switch between different Views  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Switch between different Views](#1-switch-between-different-views)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
  - [5.1 Showing the trend board as deck view](#51-showing-the-trend-board-as-deck-view)
  - [5.2 Showing the trend board as feed view](#52-showing-the-trend-board-as-feed-view)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


## 1. Switch between different Views
### 1.1 Brief Description
Switch between different Views provides the user the ability to look at the posts of the social networks in his prefered view.
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by clicking the change view button in the upper right corner.  
This interaction is the trigger for the system to either sort the posts by the single social networks and to create the single feeds for the networks or to shuffle all avaiable posts and create the single decks for every post.
The graphical description of this use case can be found in figure 2.1.3

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_items_as_decks_Mockup.png)  
Figure 2.1.1 (see button in upper right)  

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_items_as_feed_Mockup.png)  
Figure 2.1.2 (see button in upper right) 

![Figure 2.1.3](https://github.com/strebo/strebo/blob/master/documentation/UC-Switch_Views_Activity_Diagram.png)  
Figure 2.1.3

![Feature File](https://github.com/strebo/strebo/blob/master/documentation/UC-Switch_Views_feature_screenshot.png)  
[Link To Feature File](https://github.com/strebo/strebo/blob/master/features/Switch_Between_Different_Views.feature)
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
To be determined
## 4. Preconditions
The application already has to be connected to the single social networks and has got the trends of the single networks. You have to be either on the deck view or feed view to switch between them.
## 5. Postconditions
### 5.1 Showing the trend board as deck view
After this use case the system is showing the user the trend board in the deck view if the trend board was shown before in the feed view.
### 5.2 Showing the trend board as feed view
After this use case the system is showing the user the trend board in the feed view if the trend board was shown before in the deck view.  
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EQ | ~15 | 1 | - | Low |

The user clicks on a button to switch between the views. This is the EQ. The DETs are the posts shown per network.  

![](https://github.com/strebo/strebo/blob/master/documentation/UC-Switch_Views_%20Domain_Characteristic_Table.PNG)  
This results in 3.03 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).