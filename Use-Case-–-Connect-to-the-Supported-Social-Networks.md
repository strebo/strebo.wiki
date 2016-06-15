![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Connect to the Supported Social Networks**  
**Version 1.1**  
# Use Case Specification: Connect to the Supported Social Networks  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**

- [1. Connect to the Supported Social Networks](#1-connect-to-the-supported-social-networks)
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

## 1. Connect to the Supported Social Networks
### 1.1 Brief Description
This use case is something like a placeholder for or collection of several use cases that are very similar on a functional level. But they are considered as own use cases because they are very different on the implementation level. We are talking about the connection to social networks which have really divergent APIs.

Implemented are the following connections:
* Instagram
* Twitter
* SoundCloud
* YouTube
* Facebook
* 4chan
* 9gag
* Bing News

Other possible connections are:
* Reddit
* Wikipedia
* Google
* Flickr
* GitHub
* ...   

## 2. Flow of Events
### 2.1 Basic Flow
The process is triggerd by the system itself right after it has been started. The system connects to the single social networks by submitting the applications credentials. Afterwards the System holds the connections and use them to perform rerquests.

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Connect_to_the_Supported_Social_Networks_Activity_Diagram.png)  
Figure 2.1.1

[Link To Feature File of Instagram](https://github.com/strebo/strebo/blob/master/features/Connect_to_Instagram.feature)

[Link To Feature File of Twitter](https://github.com/strebo/strebo/blob/master/features/Connect_to_Twitter.feature)

[Link To Feature File of SoundCloud](https://github.com/strebo/strebo/blob/master/features/Connect_to_Soundcloud.feature)
  
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
To execute the flow, it is necessary to have a developer account and to have created an application at the specific social network.
## 4. Preconditions
The precondition is dependent of the social network. In most cases the precondition is that there is an API available, even better if there is a framework to use. Sometimes there is also an user in that specific social network set as requirement. In other cases there could be web scraping considered as an option or the analysis of files or the RSS feed.
## 5. Postconditions
After the execution of the flow, the system is able to interact with the specific social network and to make us of other use cases.
## 6. Extension Points
### 6.1 Function Points
| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| ILF (Data Collector) | 15 | - | 2 to 5 | Low |
| EIF (Network API) | 15 | - | 2 to 5 | Low |

As we do not use a database, for this Use Case DETs are defined as the number of posts that we collect from a network.
![](https://raw.githubusercontent.com/strebo/strebo/master/documentation/UC-Connect_to_the_Supported_Social_Networks_Domain_Characteristic_Table.png)  
This results in 12.12 Project Function Points for each social network use case. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).
