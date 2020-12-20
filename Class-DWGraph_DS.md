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