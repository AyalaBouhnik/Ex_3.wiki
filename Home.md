Welcome to the ex3 wiki!

In this assignment (-'3') we will implement directed weighted graph in python program, by using the data structure we have developed so far, in Java program. Including the ability to save and restore the graph from a file in Json format, calculate the shortest directed route, find the strongly connected component and more. In the third part of the assignment we will compare the code we wrote against the code we wrote in 'assignment 2' and NetworkX package.

here there is a graph of the compares that we did. It goes by order- first Java, second- our graph and third- NetworkX. Notice: we compared connected component just in Java and in our graph. 

![](https://user-images.githubusercontent.com/74878247/104652640-19b70100-56c2-11eb-99f1-461850d53f49.jpeg) 

The computer details that we did the comparisons on -

![](https://user-images.githubusercontent.com/74878247/104924763-912caf00-59a6-11eb-82e8-6d2b6d58ed75.PNG)

the main methods we have in the DiGraph class are:

def add_node(self, node id, pos)- this method adds a node to the graph. It will return true if the node was added successfully, otherwise- false. If the edge already exists or one of the nodes dose not exists the functions will do nothing.

def remove_node(self, node_id: int) – this method removes a node from the graph. . It will return true if the node was removed successfully, otherwise- false.

def remove_edge(self, node_id1: int, node_id2: int) – this method removes an edge from the graph. It will return true if the edge was removed successfully, otherwise- false.

def get_all_v(self) -this method return a dictionary of all the nodes in the graph, each node is represented using a pair (key, node_data).

def all_in_edges_of_node(self, id1: int) – this method return a dictionary of all the nodes connected to (into) node_id , each node is represented using a pair (key, weight).

def all_out_edges_of_node(self, id1: int) – this method return a dictionary of all the nodes connected from node_id , each node is represented using a pair (key, weight).

def v_size(self) – this method returns the number of vertices in this graph.

def e_size(self) – this method returns the number of edges in this graph.

def get_mc(self) -this method returns the current version of this graph, on every change in the graph state - the 'changes' variable should be increased.


GraphAlgo class- This class have the main algorithms:

def get_graph(self)- this method return the directed graph on which the algorithm works on.

def load_from_json(self, file_name: str)- this method loads a graph from a json file. It will return true if the loading was successful, otherwise- false.

def save_to_json(self, file_name: str)-this method saves the graph in JSON format to a file. It will return true if the save was successful, otherwise false.

def shortest_path(self, id1: int, id2: int)- this method returns the shortest path from node id1 to node id2 using Dijkstra's Algorithm. It will return the distance of the path, a list of the nodes ids that the path goes through. If there is no path between id1 and id2, or one of them does not exist the function returns (float('inf'),[]). int this method we used Djikstra’s algorithm. the algoithem is:
Let the node at which we are starting be called the initial node. Let the distance of node Y be the distance from the initial node to Y. Dijkstra's algorithm will assign some initial distance values and will try to improve them step by step.

Mark all nodes unvisited. Create a set of all the unvisited nodes called the unvisited set.
Assign to every node a tentative distance value: set it to zero for our initial node and to infinity for all other nodes. Set the initial node as current.[16]
For the current node, consider all of its unvisited neighbours and calculate their tentative distances through the current node. Compare the newly calculated tentative distance to the current assigned value and assign the smaller one. For example, if the current node A is marked with a distance of 6, and the edge connecting it with a neighbour B has length 2, then the distance to B through A will be 6 + 2 = 8. If B was previously marked with a distance greater than 8 then change it to 8. Otherwise, the current value will be kept.
When we are done considering all of the unvisited neighbours of the current node, mark the current node as visited and remove it from the unvisited set. A visited node will never be checked again.
If the destination node has been marked visited (when planning a route between two specific nodes) or if the smallest tentative distance among the nodes in the unvisited set is infinity (when planning a complete traversal; occurs when there is no connection between the initial node and remaining unvisited nodes), then stop. The algorithm has finished.
Otherwise, select the unvisited node that is marked with the smallest tentative distance, set it as the new "current node", and go back to step 3.
When planning a route, it is actually not necessary to wait until the destination node is "visited" as above: the algorithm can stop once the destination node has the smallest tentative distance among all "unvisited" nodes (and thus could be selected as the next "current").
You can read more about it here- https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm


def connected_component(self, id1: int)-this method finds the Strongly Connected Component(SCC) that node id1 is a part of. If the graph is None or id1 is not in the graph, the function should return an empty list [].

def connected_components(self)-this method finds all the Strongly Connected Component(SCC) in the graph. It will return the list all SCC. If the graph is None the function should return an empty list [].

def plot_graph(self) -this method plots the graph. If the nodes have a position, the nodes will be placed there. Otherwise, they will be placed in a random but elegant manner.
