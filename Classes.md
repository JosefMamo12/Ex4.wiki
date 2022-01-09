## Agent
 * Agent object handler.
### Functions 
 `public void setPos(GeoLocation pos)` 
 
 `public int getId()` 
 
 `public void setId(int id)` - 
 
 `public double getValue()` - 
 
 `public void setValue(double value)` - 
 
 `public int getSrc()` - 
 
 `public void setSrc(int src)`- 
 
 `public int getDest()`- 
 
 `public void setDest(int dest)`- 
 
 `public GeoLocation getPos()` - 
 
 `public String toString()` - 
 
 `public void setSpeed(double speed)` - 

  ********************************************************
## Pokemon

* Pokemon object handler 

## Functions

  `public double getValue()`
 
  `public void setDistance(double distance)`
  
  `public double getDistance()`
  
  `public int getType()`
  
  `public GeoLocation getPos()`
  
  `public EdgeData getEdge()`
  
  `public void setEdge(EdgeData relatedEdge)`
  
  `public String toString()`


***


## DirectedWeightedGraph

* Graph object handler

### Functions

`public NodeData getNode(int key) ` 
  
`public EdgeData getEdge(int src, int dest)` 
  
`public void addNode(@NotNull NodeData n)` 
  
`public void connect(int src, int dest, double w)` 

`public Iterator<NodeData> nodeIter()` 
 
`public Iterator<EdgeData> edgeIter()`
 
`public Iterator<EdgeData> edgeIter(int node_id)`

`public NodeData removeNode(int key)` 
 
`public EdgeData removeEdge(int src, int dest)` - 
 
`public int nodeSize()` 
 
`public int edgeSize()`
 
`public int getMC()` 
 
   ********************************************************

 
## DirectedWeightedGraphAlgorithms

* Using for running an algorithams on the above graph

### Functions

`public void init(api.DirectedWeightedGraph g)`

`public DirectedWeightedGraph getGraph()`

`public void clean()`
 
`public NodeData center()`

`public void DIJKSTRA(int src, int dest)`

`public void DIJKSTRA(int src)` 

`private void priorityItr(PriorityQueue<NodeData> pq, NodeData currNode, Iterator<EdgeData> itr)`
 
`public double shortestPathDist(int src, int dest)`
 
`public List<NodeData> shortestPath(int src, int dest)`
 
`public boolean load(String file)`
 
`private void createGraphFromJson(JsonArray jaN, JsonArray jaE)`
 
   ********************************************************
 
 ## EdgeData

* Edge of the graph Handler
 
### Functions

 `public int getSrc()`
 
 `public int getDest()`
 
 `public double getWeight()`
 
   ********************************************************
   
 ## GameManger

* Controller of the game which connect between the game server to my algorithms.

### Functions
 
 `public Client getClient()`
 
 `public ArrayList<Agent> getAgents()`
 
 `public DirectedWeightedGraphAlgorithms getGraphAlgo()`
 
 `public void setAgents(ArrayList<Agent> agents`
 
 `public GameManger(Client client, GameServer gameServer)`
 
 `public void chooseNextEdge(int agentId, int nextNode)`
 
 `public GameServer getGameServer()`
 
 `public void stop()`
 
 `public void move()`
 
 `public void start()`
 
 `public boolean isRunning()`
 
 `public void loadGraph()`
 
 `public DirectedWeightedGraph getGraph()`
 
 `public static ArrayList<Agent> loadAgents(String file)`
 
 `public static ArrayList<Pokemon> loadPokemons(String pokemonsStr)`
 
 `public String TimeToEnd()`
 
 `public static GameServer loadGameServer(String file)`
 
 `public void relatedEdge(Pokemon p)`
 
 `public void updatePokemonsInit()`
 
 `public void updatePokemons()`
 
 `public void update()`
 
 `public void updateAgents()`
 
 `public void addAgents(int agentsSize, HashMap<Integer, Integer> agentBool)`
 
 `public String getInfo()`
  
  ********************************************************

 ## GameServer

* The game information that we get from the client server created  for the game info bar at the GUI.

### Functions 
 
  `public void update(String str)`
  
  `public void setMoves(int moves)`
  
   `public int getMoves() `
   
   `public int getGrade()`
   
   `public void setGrade(int grade) `
   
   `public int getGameLevel()`
   
   `public void setGameLevel(int gameLevel)`
   
   `public String getGraph()`
   
   `public int getAgentsSize()`
 
   ********************************************************

 ## GeoLocation

* Handler of the geographical location of each node, agnet, and pokemon at the graph.

### Functions
  
  `public double x() `
  
  `public double y() `
  
  `public String toString()`
  
  `public double z()`
   
  `public double distance(api.GeoLocation g)`
  
  
  ********************************************************
 
## NodeData

* NodeData handler the vertices of the graph.

### Functions

 `public boolean equals(Object o) `
 
 `public int hashCode()`
 
 `public int getKey()`
 
 `public GeoLocation getLocation()`
 
 `public void setLocation(GeoLocation p) `
 
 `public double getWeight()`
 
 `public int getTag()`
 
 `public void setTag(int t)`
 
 `public int compareTo(NodeData o)`
 
 `public String toString()`

`public void setWeight(double w)` - 

***

