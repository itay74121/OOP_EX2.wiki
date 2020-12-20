
## Fields in the class

* private int src - the source node of the edge
* private int dest - the destination node of the edge
* private double weight - the weight of the edge
* private int tag - the tag of the edge
* private String info - the info of the edge

## Constructors summary

* public EdgeData(int src,int dest,double weight) - constructor with source node, destination node and the weight of the edge
* public EdgeData(int src, int dest,double weight, int tag, String info) - constructor with source and destination node, the weight of the edge, tag and info

## Methods summary 

* public boolean equals(Object obj) - checking if object is from EDGEDATA type

## Sub Classes

* WrapEdgeData - Wrap the important data of the edge to the json

## Examples for use of the class 

#example for creating a EdgeData and WrapEdgeData
EdgeData e1 = new EdgeData(5,6,7);// creates an edge from 5 to 6 with weight 7
// creates an edge from 5 to 6 with weight 7 tag 2 and "some info" as info
EdgeData e2 = new EdgeData(5,6,7,2,"some info");
WrapEdgeData e = e1.new WrapEdgeData(); // create a wrap around the e1 object 
// creates an object with src as 5 dest as 6 and w as 7

