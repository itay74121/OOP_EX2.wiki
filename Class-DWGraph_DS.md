## Fields in the Class

* hashmap nodes - all the nodes that are actually in the graph is in this hashmap. it maps keys to node objects
* MC - mode count, keeps track on how many changes were made in the graph.

## Constructors Summary

* public DWGraph_DS() - creates an empty graph with no nodes.
* public DWGraph_DS( DWGraph_DS g) - takes a graph g and copy all the nodes with connections to one another with weight and copy it to this graph
* public DWGRaph_DS(WrapDWGraph_Ds g) - unwrap and creates a graph 

## Methods Summary

toString - creates a string representation of the graph
equals - take another object o and say if it's equal to this graph.

## Sub Classes

* WrapDWGraph_DS - Wrap the important data of the graph to the json

## examples of use of the class 


#examples for creating a graph 
DWGraph_DS g1 = new DWGraph_DS(); // creates a new graph with no nodes and no edges
g1.add(new NodeData(5,6)); // add a node to the graph 
g1.add(new NodeData(6,7)); // add a node to the graph 
g1.connect(5,6,9); // connect nodes 5 with 6 and put weight as 9 
g1.removeNode(5);
DWGraph_DS g2 = new DWGraph_DS(g1); // creates a deep copied graph of g1
WrapDWGraph_Ds wg = g1.new WrapDWGraph_Ds(); // creates a wraped graph obejct 
DWGraph_DS g3 = new DWGraph_DS(wg); // unwrap the wraped graph and create an object from it 

