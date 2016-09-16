to be filled

In the following content the word _system_ represents the web application. The word _user_ represents a person who is using the web application.

1. The user should be able to select dataset that he is interested in from the selection from dropdown menu. 
1. After selecting the dataset, the user should be able to select a variable from the selected dataset they are interested in (what variables to select and how to select not agreed on yet). 
1. The user should be able to select a start time and end time they are interested in via a calendar element.
1. The user should be able to select station (when the dataset has stations) from where the weather data is collected.
    1. If currently viewed dataset doesn't include stations then there is no option to choose station.
    1. If there are stations available, user can select multiple stations to combine data into one graphic. ( not sure about this) 
1. The user should be able to select area in the map.
    1. The user should be able to zoom in and out of the map.
    1. The user should be able to cancel chosen area.
    1. The user should be able to reselect area.
1. The user should be able to add another dataset from the system. (how system displays it, to be decided)
1. The user should be able to combine graphs from different datasets side by side on the same page. [[Use case: Creating multiple graphs|_Use-case:-Creating-multiple-graphs]]
1. The user should be able to visualise a single dataset. [[Use case: Visualizing a single dataset|_Use-case:-Visualizing-single-dataset]]
1. The user should be able to combine different dataset graphs into one. [[Use case: Combining datasets|_Use-case:-Combining-datasets]]
    1. TODO - how and when can different graphs be merged into one?
1. After the user has selected area and variables and pressed button to receive data, the system should draw a graph with a legend on user interface.(what kind of graph, depends on data selected)
    1. The system should make an inquiry on the data.planetos.com API with the selected variables.
    1. The system should receive back data in JSON format.
    1. The system should analyze the JSON data and draw a graph.
    1. If there is no data to analyze the system should notice the user. (how, to be decided)  
1. The user should be able to save currently selected configurations. (how, to be decided)
1. The user should be able to share user defined configurations using permalinks. [[Use case: Sharing|_Use-case:-Sharing]]