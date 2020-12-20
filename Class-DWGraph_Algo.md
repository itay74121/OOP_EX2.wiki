
## Fields in the Class

* graph g - a graph instance called g

## Constructors Summary

* public DWGraph_Algo() - puts null inside g and does nothing
* public DWGraph_Algo(directed_weighted_graph g) - constructor that takes a graph and put it in g

## Methods Summary

* all methods in the class are from the interface

## examples for creating DWGraph_Algo

DWGraph_DS g1 = new DWGraph_DS(); // assumming that in g1 there are some nodes and edges 
DWGraph_Algo ga1 = new DWGraph_Algo(g1); // create a graph algo object with graph
DWGraph_Algo ga2 = new DWGraph_Algo(); // create a graph algo object with no graph
ga2.init(g1); // init into ga2 the graph g1;
ga1.isConnected(); will determime if the graph is connected 
ga1.save(file); // will save the graph in json format 

