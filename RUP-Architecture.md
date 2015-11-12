![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Software Architecture Document**  
**Version 1.0**
# Software Architecture Document
##  1. Introduction
  
### 1.1 Purpose
  
### 1.2 Scope
  
### 1.3 Definitions, Acronyms, and Abbreviations
  
### 1.4 References
  
### 1.5 Overview
  
## 2. Architectural Representation

We use Google's AngularJS as our MVC framework in the project. This MVC enables us to create a really flexible client side single page web application which fits perfectly in our vision of strebo, the social trend board, and of showing real time trends.

Because of the requirement of real time capability and the fact we build a single page web application we decided to use a a client sided MVC framework. So we will provide only the data from our server that will be consumed by our client.

![](http://fs5.directupload.net/images/151112/rog2rn42.png)
  
## 3. Architectural Goals and Constraints
  
## 4. Use-Case View
  
### 4.1 Use-Case Realizations
  
## 5. Logical View
  
### 5.1 Overview
  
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
  