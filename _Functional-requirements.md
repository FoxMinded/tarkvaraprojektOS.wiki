In the following content the word _system_ represents the web application. The word _user_ represents a person who is using the web application. (#nr behind a requirement links to the corresponding issue).
* Station- an institution that collects weather data
* Dataset- A collection of information (In our project's context, it is weather data).

1. The user should be able to select dataset that he is interested in from the selection from dropdown menu. [#15](https://github.com/FoxMinded/tarkvaraprojektOS/issues/15)
1. After selecting the dataset, the user should be able to select a variable from the selected dataset they are interested in. [#16](https://github.com/FoxMinded/tarkvaraprojektOS/issues/16)
1. The user should be able to select a start time and end time (in UTC time) they are interested in via a calendar element. [#13](https://github.com/FoxMinded/tarkvaraprojektOS/issues/13)
1. The user should be able to select station (when the dataset has stations) from where the weather data is collected.
    1. If currently viewed dataset doesn't include stations then there is no option to choose station.
    1. If there are stations available, user can select multiple stations to combine data into one graphic. 
1. The user should be able to select area in the map. [#12](https://github.com/FoxMinded/tarkvaraprojektOS/issues/12)
    1. The user should be able to zoom in and out of the map with a button click.
    1. The user should be able to remove chosen point by clicking a button "Remove mark" on the corner of the map.
    1. The user should be able to reselect point by clicking a button "Mark a point" on the corner of the map.
1. The user should be able to add another dataset from the system.
1. The user should be able to combine graphs from different datasets side by side on the same page. [[Use case: Creating multiple graphs|_Use-case:-Creating-multiple-graphs]] [#25](https://github.com/FoxMinded/tarkvaraprojektOS/issues/25)
1. The user should be able to visualize a single dataset. [[Use case: Visualizing a single dataset|_Use-case:-Visualizing-single-dataset]] [#17](https://github.com/FoxMinded/tarkvaraprojektOS/issues/17)
1. The user should be able to combine different dataset graphs into one. [[Use case: Combining datasets|_Use-case:-Combining-datasets]] [#26](https://github.com/FoxMinded/tarkvaraprojektOS/issues/26)
1. After the user has selected area and variables and pressed button to generate graph, the system should draw a graph with a legend on UI and also show units and the name of variables on the graphs's axises.
    1. The system should make an inquiry on the data.planetos.com API with the selected variables.
    1. The system should receive back data in JSON format.
    1. The system should analyze the JSON data and draw a graph.
    1. If there is no data to analyze the system should notify the user.  
1. The user should be able to share user defined configurations using permalinks. [[Use case: Sharing|_Use-case:-Sharing]]
    1. When the user reconfigures the dashboard then the permalink for the previous configuration is removed and the used would have to create a new permalink.
1. The user should be able to remove graph by clicking "remove" button. [#30](https://github.com/FoxMinded/tarkvaraprojektOS/issues/30)