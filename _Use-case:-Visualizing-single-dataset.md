### Primary actor:
User

### Preconditions: 
User is on the dashboard.

### Main success scenario:
1. User selects an area on the map they want the information on by clicking on the map. 
The chosen area contains one or more stations from our database.
2. User selects a dataset they are interested in.
Possible variables for given dataset are added to the drop-down menu named 'variables' below. 
3. User picks variables.
Timeframe is limited based on chosen variables and location - forecast for the future might be forbidden or limited for a certain amount of time (for example, a year).
4. User picks the timeframe they want the information for.
Information exists for chosen timeframe or a forecast is calculated for the future.
5. User clicks 'Generate graph'.
A graph is generated for given variables and timeframe based on requests from the database.

### Alternate scenario:
1. User selects an area on the map they want the information on by clicking on the map. 
The chosen area does not contain a stations from our database. 
User selects either a broader area or another area of interest.
2. User selects a dataset they are interested in.
No variables are added to the drop-down menu below.
User selects another dataset of interest. 
3. User picks variables.
No information is available for a given variable yet.
User picks another variable or fewer variables than the first time.
4. User picks the timeframe they want the information for.
User cannot find information for chosen timeframe and goes back to point (3) to pick another variables or to point (1) to pick another location.
5. User clicks 'Generate graph'.
A graph is generated for given variables and timeframe based on requests from the database.

### Functional requirement covered:
(1) The user should be able to select dataset that he is interested in from the selection from dropdown menu.

(2) After selecting the dataset, the user should be able to select a variable from the selected dataset they are interested in (what variables to select and how to select not agreed on yet).

(3) The user should be able to select a start time and end time they are interested in via a calendar element.

(4) The user should be able to select station (when the dataset has stations) from where the weather data is collected.

(5) The user should be able to select area in the map.

(8) The user should be able to visualise a single dataset.

(10) After the user has selected area and variables and pressed button to receive data, the system should draw a graph with a legend on user interface.(what kind of graph, depends on data selected)

[Functional requirements](https://github.com/FoxMinded/tarkvaraprojektOS/wiki/_Functional-requirements)

### Related issues:
* [Select area](https://github.com/FoxMinded/tarkvaraprojektOS/issues/12)
* [Select dataset](https://github.com/FoxMinded/tarkvaraprojektOS/issues/15)
* [Select variable](https://github.com/FoxMinded/tarkvaraprojektOS/issues/16)
* [Select start and end date](https://github.com/FoxMinded/tarkvaraprojektOS/issues/13)
* [Graph visualization](https://github.com/FoxMinded/tarkvaraprojektOS/issues/17)

### Related mockups
[Focus on one graph](https://github.com/FoxMinded/tarkvaraprojektOS/wiki/_UI-mockups#focus-on-one-graph)