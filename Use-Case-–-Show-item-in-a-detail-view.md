![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Show item in a detail view**  
**Version 1.1**  
# Use Case Specification: Show item in a detail view  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Show item in a detail view](#1-show-item-in-a-detail-view)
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


## 1. Show item in a detail view
### 1.1 Brief Description
Show item in a detail view gives the user the ability to get more information about a selected post. In the detail view, the posted media as well as the posted text and hastags are shown in it's full size.
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by clicking on a selected post.  
This interaction is the trigger for the system to open the specific post in a popup window and to show all of its details (shown in figure 2.1.1), which are partially reduced in the previous view.  
The user is able to close the popup window by clicking anywhere outside the popup window.
The graphical description of this use case can be found in figure 2.1.2    

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_item_detail_view_Mockup.png)  
Figure 2.1.1

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_item_detail_view_Activity_Diagram.png)  
Figure 2.1.2

![Feature File](https://github.com/strebo/strebo/blob/master/documentation/UC-Show_item_detail_view_feature_screenshot.png)  

[Link To Feature File](https://github.com/strebo/strebo/blob/master/features/Show_Item_In_Detail_View.feature)
  
### 2.2 Alternative Flows
No alternative flows determined  

## 3. Special Requirements
There has to be posts on the dashboard, either the trend or private dashboard shown as a feed or deck view, so the user can click on a post. So there is a dependency to several other Use Cases.

## 4. Preconditions
The application already has to be connected to the single social networks, has got the trends of the single networks as well as embedded them in to the Trend-Board.  


## 5. Postconditions
After this Use-Case the application shows the user all relevant information and details about the selected item.  
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EO | 1-5 | 1 | - | Low |
| ILF | 1 | - | 2 to 5 | Low |

The DETs for EO is the number of different information from the post shown in the detail view (eg, Name, Time, Picture).  
The FTRs for EO is the number of posts seen in detail view (there can be only one post be shown in detail view at a time).
The DETS for ILF is the number of posts explicit loaded from the collected posts (to be shown in detail view).

![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/UC-Show_item_detail_view_Domain_Characteristic_Table.PNG)  

This results in 11.11 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).


