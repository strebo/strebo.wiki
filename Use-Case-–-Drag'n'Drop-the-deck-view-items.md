![](https://github.com/strebo/strebo/blob/master/resources/logo-large-with-subtitle.png)  
**Drag'n'Drop the deck view items**  
**Version 1.0**  
# Use Case Specification: Drag'n'Drop the deck view items  

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  

- [1. Drag'n'Drop the deck view items](#1-dragndrop-the-deck-view-items)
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


## 1. Drag'n'Drop the deck view items
### 1.1 Brief Description
Drag'n'Drop the deck view items gives the user the ability to sort the Networks on the deck view according to his likes.
## 2. Flow of Events
### 2.1 Basic Flow
The use case starts with the user interacting with the website by clicking on the "Switch to deck view" button. When the deck view is shown, the user can drag and drop the deck views according to his likes.

![Figure 2.1.1](https://github.com/strebo/strebo/blob/master/documentation/UC-Drag'n'Drop_the_deck_view_items_Mockup.png)  
Figure 2.1.1

![Figure 2.1.2](https://github.com/strebo/strebo/blob/master/documentation/UC-Drag'n'Drop_the_deck_view_items_Activity_Diagram.png)  
Figure 2.1.2
### 2.2 Alternative Flows
No alternative flows determined  
## 3. Special Requirements
The user has to use a supported browser.
## 4. Preconditions
The deck view has to be implemented.
## 5. Postconditions
There are no postconditions.
## 6. Extension Points
### 6.1 Function Points

| Transaction | DETs | FTRs | RETs | Complexity |
| --- | --- | --- | --- | --- |
| EQ | ~15 | 1 | - | Low |

When the user Drags and Drops one of the decks in the Deck View he creates an EQ (which in this case is the user creating an event causing the scope to reload).  

![](https://github.com/strebo/strebo/blob/master/documentation/UC-Drag'n'Drop_the_deck_view_items_Domain_Characteristic_Table.png)

This results in 3.03 Project Function Points. These Function Points are calculated in consideration of the project's [Complexity Adjustment Table](https://github.com/strebo/strebo/wiki/FP-%E2%80%93-Complexity-Adjustment-Table).