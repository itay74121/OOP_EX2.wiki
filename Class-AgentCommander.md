## Fields in the class

* private ArrayList<CL_Agent> agents - array list of agents
* private ArrayList<CL_Pokemon> pokemons - array list of pokemons
* private HashMap<CL_Pokemon,Boolean> map - hashmap from pokemon to agent
* private DWGraph_DS graph - the graph
* private game_service game - the game service
* private ArrayList<Thread> agentsthreads - thread that will help us start all the agents

## Constructor

* AgentCommander(game_service g) - constructing commander by getting graph

## Method Summary

* java.util.ArrayList<CL_Agent>	getAgents() - returning arraylist with agents
* void	run()	 
* void	spawn (int agents - initiate the cl_agents arraylist and set the agents some objects information 
* int	sum() - the total score of all agents 
* void	updateEdges() - setting the edge for every pokemon.
