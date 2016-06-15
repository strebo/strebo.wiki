![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Connect to Supported Social Media Network Accounts**  
**Version 1.1**  
# Use Case Specification: Connect to Supported Social Media Network Accounts  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Connect to supported Social Media Network Accounts](#1-connect-to-supported-social-media-network-accounts)
  - [1.1 Brief Description](#11-brief-description)
- [2. Flow of Events](#2-flow-of-events)
  - [2.1 Basic Flow](#21-basic-flow)
  - [2.2 Alternative Flows](#22-alternative-flows)
- [3. Special Requirements](#3-special-requirements)
  - [3.1 Internet Access](#31-internet-access)
  - [3.2 Avaialability of the social networks](#32-avaialability-of-the-social-networks)
  - [3.3 Social Media Account](#33-social-media-account)
  - [3.4 Functions of the APIs](#34-functions-of-the-apis)
- [4. Preconditions](#4-preconditions)
- [5. Postconditions](#5-postconditions)
  - [5.1 Showing the trend board](#51-showing-the-trend-board)
  - [5.2 Showing failure message](#52-showing-failure-message)
- [6. Extension Points](#6-extension-points)
  - [6.1 Function Points](#61-function-points)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->
  

## 1. Connect to supported Social Media Network Accounts
### 1.1 Brief Description
To make a personal dashboard with personal relevant content for the user available it is needed to connect its social media account from supported social media networks to strebo.  
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with a click on a social media network in the social media bar in the bottom of the page. If the user is already connected to the network it happens nothing. If not it popups a login page of the corresponding network. Maybe the user have to input his login credentials and accept that strebo get access to personal information of this account. If the login procedure was successful the personal dashboard will be available and the user can see that he is connected to this special social media network in the 'connector bar'.  

![MockUp_1](https://github.com/strebo/strebo/blob/master/documentation/UC-Connect_Supported_Social_network_Accounts_Mockup_connect_Network_accounts%20I.png)  
![MockUp_2](https://github.com/strebo/strebo/blob/master/documentation/UC-Connect_Supported_Social_network_Accounts_Mockup_Login_Popup.png)  
Mockup  

![Activity Diagram](https://github.com/strebo/strebo/blob/master/documentation/UC-Connect_to_the_Supported_Social_Network_Accounts_Activity_Diagram.png)  
Activity Diagram  

![Feature File](https://github.com/strebo/strebo/blob/master/documentation/UC-Connect_Supported_Social_network_Accounts_feature_screenshot.PNG)
  
[Link To Feature File](https://github.com/strebo/strebo/blob/master/features/Connect_to_Supported_Network_Accounts.feature)  
  
### 2.2 Alternative Flows
No alternative flows determined.  
## 3. Special Requirements
### 3.1 Internet Access
Without access to the internet it is not possible for the system to interact with the social networks. So there is no way to login to a social media network.  
### 3.2 Avaialability of the social networks
If a social network is temporarily not available, the user can't connect to it.  
### 3.3 Social Media Account
The user only can connect to a social media network if he has a account in this special network. In addition he has to give strebo the access rights to several personal information such as his personal feed.  
### 3.4 Functions of the APIs
The single APIs of the different social networks have to enable the possibility of SSO connections to applications.  
## 4. Preconditions
There are no preconditions for this use case. It can be performed at any state of the application.  
## 5. Postconditions
### 5.1 Showing the trend board
After a successful flow of this use case, the system is able to add the social network to the personal dashboard.  
### 5.2 Showing failure message
If an error occurred within the process of the use case, depending of the occuring error the social network or the server shows the user a message with information about the occured error.  
The process then is interrupted and has to be started again.  
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EO | ~15 | 1 | - | Low |
| EQ | ~15 | 1 | - | Low |
| ILF | 15 | - | 2 to 5 | Low |
| EIF | 15 | - | 2 to 5 | Low |

The EO is the data that the user gets displayed after successfully accessing the Personal Board.  
The EQ is the user clicking on a "Login-Icon".  
The ILF is the Data Collector.  
The EIF is the API that is used to login and collect posts.  


![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/UC-Connect_Supported_Social_network_Accounts_Domain_Characteristic_Table.png)

This results in 19.19 Project Function Points for each social network use case. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).