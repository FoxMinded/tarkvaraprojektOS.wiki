to be filled

In the following content the word _system_ represents the web application. The word _user_ represents a person who is using the web application.

1. The user should be able to select dataset that he is interested in. (Datasets are listed like in planetos homepage?) 
1. The user should be able to select variables to minimize the data.(what variables to select and how to select not agreed on yet)
1. The user should be able to select station from where the weather data is collected.
    1. If currently viewed dataset doesn't include stations then there is no option to choose station.
    1. If there are stations available, user can select multiple stations to combine data into one graphic. ( not sure about this) 
1. The user should be able to select area in the map. (how, to be decided, maybe like in opennex website)
    1. The user should be able to zoom in and out in the map.
    1. The user should be able to cancel chosen area.
    1. The user should be able to reselect area.
1. The user should be able to add another dataset. (how system displays it, to be decided)
1. The user should be able to combine different dataset graphs into one.
    1. 
1. After the user has selected area and variables and pressed button to receive data, the system should draw a graph with a legend on user interface.(what kind of graph, depends on data selected)
    1. The system should make a inquiry on the data.planetos.com API with the selected variables.
    1. The system should receive back data in JSON format.
    1. The system should analyze the JSON data and draw a graph.
    1. If there is no data to analyze the system should notice the user. (how, to be decided)  
1. The user should be able to save currently selected input. (how, to be decided)
1. 