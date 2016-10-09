### Primary actor:
User

### Preconditions: 
User has already created at least one graph.

### Main success scenario:
1. User pushes the button 'Add another graph'.
2. Input data possibilities are reset for the user while the data from the first graph is still visualized on a graph underneath.
3. User goes through the process of creating a new graph as described in the use case of 'Visualizing single dataset'.
4. New graph is created below the old graph(s). 

### Alternate scenario: 
1. User pushes the button 'Add another graph'. An error message appears with the message that too many graphs are already visualized.
2. User chooses option 'Remove graph' for at least one of the graphs currently visualized.
3. User goes through the process of creating a new graph as described in the use case of 'Visualizing single dataset'.
4. New graph is created below(?next to?) the old graph. 

### Functional requirement covered:
(7) The user should be able to combine graphs from different datasets side by side on the same page. 

(1)-(5),(8),(10) from the use case 'Visualizing single dataset'.

[Functional requirements](https://github.com/FoxMinded/tarkvaraprojektOS/wiki/_Functional-requirements)

### Related mockup
[Multiple graphs](https://github.com/FoxMinded/tarkvaraprojektOS/wiki/_UI-mockups#multiple-graphs)