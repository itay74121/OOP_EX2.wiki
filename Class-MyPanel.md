## Class MyPanel

## Fields in the class

* private Dimension screensize - the size of the screen
* private double fractionX - the X of the panel
* private double fractionY - the Y of the panel
* private DWGraph_DS graph - the graph
* private ArrayList<CL_Pokemon> pokemons - list of pokemons
* private ArrayList<CL_Agent> agents - list of agents
* private Range XR - the x distance to the frame
* private Range yr - the y distance to the frame
* private long time - how much time the program is running

## Constructor Summary

* MyPanel(double fractionX, double fractionY) - create the panel using X and Y

## Method Summary

* double	getFractionX() - get the X
* double	getFractionY() - get the Y
* void	paint (java.awt.Graphics g) - draw the graph with the pokemons and agents
* void	setFractionX (double fractionX) - set the X size of the frame
* void	setFractionY(double fractionY) - set the Y size of the frame
* void	update_xr_yr(int w, int h) - if the size of the frame changed the function changing the graph size
