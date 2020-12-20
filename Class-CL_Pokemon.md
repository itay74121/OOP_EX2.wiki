### Fields in the class

* private edge_data _edge - the edge where the pokemon is standing
* private double _value - the value of the pokemon
* private int _type - type of the pokemon (if he is going from the bigger node to the smaller or reverse)
* private Point3D _pos - cordinations of the pokemon
* private double min_dist - minimal distance to the pokemon

## Constructor Summary

* CL_Pokemon(Point3D p, int t, double v, double s, edge_data e) - pokemon constructor

## Method Summary

* boolean	equals(java.lang.Object obj) - checking if  obj is pokemon
* edge_data	get_edge() - pokemon edge he is standing on 
* Point3D	getLocation() - pokemons location
* double	getMin_dist() - minimal distance to the pokemon
* int	getType() - pokemons type
* double	getValue() - pokemons value 
* static CL_Pokemon	init_from_json(java.lang.String json) - create pokemon from json
* void	set_edge(edge_data _edge) - set edge to pokemon where he will stand
* void	setMin_dist(double mid_dist) - set minimale distance to the pokemon
* void	setMin_ro(double min_ro)	
* java.lang.String	toString() - converte to string

## example for use of pokemon 
-- create a pokemon at location (1,1,1) of type -1 value 8 and null edge 

CL_Pokemon pokemon = new CL_Pokemon(new Point3D (1,1,1), -1,8,0,null);

pokemon.getMin_dist(); //get the minimal distance to that pokemon 

pokemon.getValue(); // get the value of the pokemon

