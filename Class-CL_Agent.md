## Fields in the class

* private static int dest = 0 - the destination the agent need to go to
* private int id - id of agent
* private geo_location pos - location of agent
* private double speed - speed of an agent
* private edge_data currEdge - current edge the agent standing on
* private node_data currNode - current node the agent standing on
* private directed_weighted_graph graph - the graph
* private CL_Pokemon currFruit - current pokemon the agent will follow
* private double value - the score of the agent
* private game_service gameservice - the game service
* private ArrayList<CL_Pokemon> Priority_pokemons - array list of pokemons sorted by priority

## Constructor Summary

* CL_Agent(directed_weighted_graph g, int start_node) - constructor for agent that gets graph and starting node
* CL_Agent(directed_weighted_graph g, int id, int src_node, double value, double speed, geo_location pos) - constructor that getting graph, id for agent, value, speed, location, and start node

## Method Summary

* boolean - equals(java.lang.Object a)	 
* edge_data - getCurrEdge()	returning the edge the agent standing on
* CL_Pokemon - getCurrFruit()	returning the pokemon that this agent following right now
* int	getDest() - returning the destination
* int	getID() - returning agents id
* geo_location	getLocation() - returning agents geolocation
* int	getNextNode() - returning the dest node of the edge the agent standing on
* double	getSpeed() - returning agents speed
* int	getSrcNode() - getting the nose you are standing on
* double	getValue() - returning the value
* boolean	isMoving() - returning the current edge the agent standing on
* void	run() - the main function.
* void	setCommander(AgentCommander commander) - setting agents commander (there is only 1 so its starting the commander)
* void	setCurrFruit(CL_Pokemon curr_fruit) - setting the pokemon that the agent will start to follow
* void	setCurrNode(int src) - setting agents current node
* void	setGameService(game_service g) - setting game service
* void	setSpeed(double v) - setting agents speed 
* void	update(java.lang.String json) - updating from JSON to regular veriabels
* void	updatePqueue(java.lang.String pokemons) - updating the array list that sorting the pokemons, the first pokemon is the best to go to and the last pokemon is the worse

## examples of use of the class 



#example of use of CL_Agent 
// assume graph g 
CL_Agent agent = new CL_Agent(g,0); // create an agent that starts at node 0
//  create a new agent using the full contructor 
// id of agent is 1 5 is the src node 8 is the value 2 is the speed of the agent
// the location of the agent is (1,1,1)
CL_Agent agent = new CL_Agent(g,1,5,8,2, new GeoLocation(1,1,1));
// assume game as gameservice 
agent.setSpeed(5); // sets the speed of the agent into 5
agent.setGameService(game);// sets the agents game service 



