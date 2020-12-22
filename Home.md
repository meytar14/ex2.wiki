# arena
## method summary
Modifier and Type	Method	Description
java.util.List<java.lang.String>	get_info()	returns the info of the arena
java.util.List<CL_Agent>	getAgents()	 
static java.util.List<CL_Agent>	getAgents​(java.lang.String aa, directed_weighted_graph gg)	 
directed_weighted_graph	getGraph()	returns the graph of the arena
java.util.List<CL_Pokemon>	getPokemons()	return the pokemons of the arena
static java.util.ArrayList<CL_Pokemon>	json2Pokemons​(java.lang.String fs)	make an ArratList of pokemons from the string input
void	set_info​(java.util.List<java.lang.String> _info)	 
void	setAgents​(java.util.List<CL_Agent> f)	set the agents of the arena
void	setGraph​(directed_weighted_graph g)	set the graph of the arena
void	setPokemons​(java.util.List<CL_Pokemon> f)	set the pokemons of the arena
static void	updateEdge​(CL_Pokemon fr, directed_weighted_graph g)	 
static Range2Range	w2f​(directed_weighted_graph g, Range2D frame)	return a Range2Range from graph g to frame.
