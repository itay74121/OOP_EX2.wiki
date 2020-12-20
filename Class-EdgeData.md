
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

### WrapEdgeData - Wrap the important data of the edge to the json
