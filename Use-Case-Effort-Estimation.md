|  Use Case | Documentation  | Coding  | Testing  | Total  | FP |
|---|---|---|---|---|---|
| Show item in a detail view  | 4h  |  5h | 2h  | 11h  | 11.11 |
| Show items as feed  |  4h | 6h  | 3h  |  13h | 12.12 |
| Show items by social networks as decks  | 4h  | 5h  |  3h | 12h  | 12.12 |
| Show Trends of Supported Networks  |  4h | 4h  | 4h  | 12h  | 10.1 |
| Switch between different Views  | 4h  | 1h  | 1h  | 6h  | 3.03 |
| Connect to Twitter  | 1h  | 7h  | 1h  |  9h | 12.12 |
| Connect to Instagram  | 1h  | 6h  | 1h  |  8h | 12.12 |
| Connect to SoundCloud  | 1h  | 6h  | 1h  | 8h  | 12.12 |
| Connect to YouTube | | | | | 12.12 |
| Connect to 9gag | | | | | 12.12 |
| Connect to 4Chan| | | | | 12.12 |
| Connect to Bing| | | | | 12.12 |
| Connect to Facebook| | | | | 12.12 |
| Search for Topics and Hashtags | | | |  | 10.1 |
| Show Newsfeed of your Networks | | | |  | 10.1 |
| Drag'n'Drop the deck view items | | | |  | 3.03 |
| Show Trends depending on Areas Countries | | | |  | 10.1 |
| Connect to Supported Social Media Network Accounts | | | |  | 19.19 |

![FP Calculation Graph](https://raw.githubusercontent.com/strebo/strebo/master/documentation/FP_Estimation_Graph.png) 
<sub>**Hint**: Because of the small range of function points some Use Cases are overlapping in this diagram, so it seems to be few dots on this diagram.*</sub>

“Show items by Networks as Deck” as well as “Connect to Twitter” is an anomaly.
While more time was needed to create the Network Decks and to actually make them look good, the basic coding for implementing Twitter Newsfeed needed less time than the FP would imply.  

According to the FP Calculation for the second semester, the Use Case “Connect to Supported Network Accounts” is not in the graph, as this would cause the graph to be unreadable.  

Furthermore it could be that the estimated time for the Use Cases in the second semester is not necessarily correct, as they were hard to calculate as we have connections to APIs and not every API behaves the same way.

*The reason for the low range is that we don't have any database, we don't persist data, we don't write data back. So Function Points seems to be optimized on backend applications and gives very much function points for backend and database logic, but we have a heavy client side application.