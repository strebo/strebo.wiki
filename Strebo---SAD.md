![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Software Architecture Document**  
**Version 1.0**  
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
- [3. Architectural Goals and Constraints](#3-architectural-goals-and-constraints)
- [4. Use-Case View](#4-use-case-view)
  - [4.1 Use-Case Realizations](#41-use-case-realizations)
- [5. Logical View](#5-logical-view)
  - [5.1 Overview](#51-overview)
  - [5.2 Architecturally Significant Design Packages](#52-architecturally-significant-design-packages)
- [6. Process View](#6-process-view)
- [7. Deployment View](#7-deployment-view)
- [8. Implementation View](#8-implementation-view)
  - [8.1 Overview](#81-overview)
  - [8.2 Layers](#82-layers)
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
  
### 1.4 References
to be determined
  
### 1.5 Overview
The rest of this document contains information about the used framework, and the architectural goals that shall be reached.
  
## 2. Architectural Representation

We use Google's AngularJS as our MVC framework in the project. This MVC enables us to create a really flexible client side single page web application which fits perfectly in our vision of strebo, the social trend board, and of showing real time trends.

Because of the requirement of real time capability and the fact we build a single page web application we decided to use a a client sided MVC framework. So we will provide only the data from our server that will be consumed by our client.

![](http://fs5.directupload.net/images/151112/rog2rn42.png)
  
## 3. Architectural Goals and Constraints
  
## 4. Use-Case View
  
### 4.1 Use-Case Realizations
  
## 5. Logical View
  
### 5.1 Overview

![](http://fs5.directupload.net/images/151115/79vbwd33.png)
  
### 5.2 Architecturally Significant Design Packages
  
## 6. Process View
  
## 7. Deployment View
  
## 8. Implementation View
  
### 8.1 Overview
  
### 8.2 Layers
  
## 9. Data View

At the moment it isn't necessary to persist data. Our core Use Cases only need real time data from social networks, so there is no need to save data. But it is possible that we will implement later some Use Cases that need, maybe we will add (perhaps only preventively) a database later on.
  
## 10. Size and Performance
  
## 11. Quality
  