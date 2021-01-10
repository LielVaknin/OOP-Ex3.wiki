This class implemented in the DiGraph file which included in the src package using the definition of GraphInterface. It represents a directed weighted graph.

#### Variables in this class: <br />
* *_ _ node_size* - Represents the number of nodes in the graph.<br />
* *_ _ edge_size* - Represents the number of directional edges in the graph.<br />
* *_ _ mc* (mode count) - Counts changes in the graph.<br />
* *_ _ nodes* - Represents a dictionary of all nodes in the graph.<br />
* *edges* - Represents a nested dictionary of all nodes in the graph and their dictionary of neighbors connected from each one of them.<br />
* *end_edges* - Represents a nested dictionary of all nodes in the graph and their dictionary of neighbors connected to (into) each one of them.

_ _nodes, edges and end_edges which mentioned above implemented in a data structure - dictionary.
The first one implemented with a dictionary, the second and the third with a nested dictionary.<br />
The reason for using this data structure is because operations like get item / set item / delete item executes at time complexity O(1).

#### DiGraph methods: <br />

* *def _ _ init _ _(self)* - This _ _ *init* _ _ method initializes all the variables mentioned above.
* *def v_size(self) -> int* - Returns the number of vertices in this graph.
* *def e_size(self) -> int* - Returns the number of edges in this graph.
* *def get_all_v(self) -> dict* - Returns a dictionary of all the nodes in the graph, each node is represented using a pair (node_id, node_data).
* *def all_in_edges_of_node(self, id1: int) -> dict* - Returns a dictionary of all the nodes connected to (into) node_id , each node is represented using a pair (other_node_id, weight).
* *def all_out_edges_of_node(self, id1: int) -> dict* - Returns a dictionary of all the nodes connected from node_id, each node is represented using a pair (other_node_id, weight).
* *def get_mc(self) -> int* - Returns the current version of this graph, on every change in the graph state - the mc should be increased.
* *def add_edge(self, id1: int, id2: int, weight: float) -> bool* - Adds an edge to the graph. Returns True if the edge was added successfully, False otherwise. If the edge already exists or one of the nodes dose not exists the functions will do nothing.
* *def add_node(self, node_id: int, pos: tuple = None) -> bool* - Adds a node to the graph. Returns True if the node was added successfully, False otherwise. If the node id already exists the node will not be added.
* *def remove_node(self, node_id: int) -> bool* - Removes a node from the graph. Returns True if the node was removed successfully, False otherwise. If the node id does not exists the function will do nothing.
* *def remove_edge(self, node_id1: int, node_id2: int) -> bool* - Removes an edge from the graph. Returns True if the edge was removed successfully, False otherwise. If such an edge does not exists the function will do nothing. 
* *def set_edges(self, edges_dict, end_edges_dict)* - Sets edges and end_edges with given dictionaries.
* *def _ _ str _ _(self)* - Returns a string which represents the graph.
* *def _ _ copy _ _(self)* - Performs a deep copy of the graph.
  



