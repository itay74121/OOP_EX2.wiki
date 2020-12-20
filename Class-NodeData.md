

## Fields in the Class

* int key - is a unique key of the node
* int tag - is a value that represent the weight to the node from the src.
* double weight - is a weight of the edge between 2 nodes
* GeoLocation location - the location of the node
* String info - some information in string form about the node
* hashmap neighbors - is a hashmap that takes a key and gives a node back
* hashmap neighborsedges - is a hashmap that takes a key of a node and gives the weight from this node to the other.

## Constructors Summary

* public NodeData(int key, double weight) - node constructor with key and weight
* public NodeData(int key, int tag, double weight,String info, GeoLocation location) - constructor with key, tag, weight, info and geolocation

## Methods Summary

* equals - takes an object o and tests if it equals to this nod
* getNiWeights - return the neighbors weights hashmap
* setKey - is a private method since changing the key shouldn't be possible outside the class, and all it does is set a new key
* addNi - takes a neighbor of node_info and weight of double and connect them and update the weights.
* hasNi- check if this node is a neighbor of another 
* getweight - get the weight between this node and a different node.
* toString - return a string representation of a node
* public boolean removeNi_otherway(NodeData node) - checking if between 2 connected nodes, there is only connection from 2 to 1
* public boolean removeNi_oneway(NodeData node) - checking if between 2 connected nodes, there is only connection from 1 to 2
* public boolean removeNi_complete(NodeData node) - checking if all neighbors have been removed

## Sub Classes 

* WrapNodeData - Wrap the important data of the node to the json

