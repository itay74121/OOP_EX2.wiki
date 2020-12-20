## Fields in the class

* private MyPanel panel - the panel
* private DWGraph_DS graph_ds - the graph
* private ArrayList<CL_Pokemon> pokemons - list of pokemons
* private ArrayList<CL_Agent> agents - list of agents
* private Dimension screen_size - the screen size
* private double fractionX - the Y size
* private double fractionY - the X size 
* private String graph_json - the String of the graph
* private String pokemons_json - the String of pokemons
* private JButton gobackbutton - go back to login frame
* private game_service game - the game service

## Constructor Summary

* MyFrame2(double fractionX, double fractionY) - create the panel using X and Y

## Method Summary

* double	getFractionX() - get the X
* double	getFractionY() - get the Y
* static void - main(java.lang.String[] args)	 
* void	run()	 
* void	setFractionX(double fractionX) - set X size of the graph
* void	setFractionY(double fractionY) - set Y size of the graph
* void	setGame(game_service g) - set game
* void	updateFrame(java.lang.String jgraph, java.lang.String jpokemon, java.util.List<CL_Agent> jagent, long time) - updating the frame
