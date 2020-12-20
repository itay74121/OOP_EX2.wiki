## Fields in the class

* public static final double EPS1 = 0.001, EPS2=EPS1*EPS1 - double that will help us check distances
* private directed_weighted_graph _gg - the graph 
* private List<CL_Agent> _agents - list of agents
* private List<CL_Pokemon> _pokemons - list of agents

## Constructor Summary

* Arena() - default constructor

## Method Summary

* directed_weighted_graph	getGraph() - return the graph
* static java.util.ArrayList<CL_Pokemon>	json2Pokemons(java.lang.String fs) - return array list of pokemons converted from json	 
* void	setAgents(java.util.List<CL_Agent> f) - set agents list
* void	setGraph(directed_weighted_graph g) - set graph
* void	setPokemons(java.util.List<CL_Pokemon> f) - set pokemons list
* static void	updateEdge(CL_Pokemon fr, directed_weighted_graph g) - updating pokemons edge he is standing on
* static Range2Range	w2f(directed_weighted_graph g, Range2D frame) - returning range between frame and point on the field 
* boolean isOnEdge() - return if the pokemon standing on specific edge