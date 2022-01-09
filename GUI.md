* Main Package for drawing the graph, agents, pokemons and details stuff.
* Used java awt package.

## Functions

`protected void paintComponent(Graphics g)` -  Paint method.

`private void drawInfo(Graphics2D g2d)` - Draw the info that we get from the server.

`private void drawGraph(Graphics2D g2d)` - Main function which iterate over all the graph nodes and edges and send to private function for each component.

`private void drawPokemon(Graphics2D g2d, Pokemon pokemon)` - Draw a pokemon depnend on their values and location.

`private void drawAgent(Graphics2D g2d, Agent agent)` -Draw an agent by given geo location from the server.

`private void drawEdge(Graphics2D g2d, EdgeData edge)` - Draw an edge by location of the two nodes.

` private void drawNode(Graphics g2d, NodeData next)` - Draw a node by geo location position.

`private void resize()` - Control the size of the GraphDraw range.

` private Range2D graphRange()` - To get relation between geo location to the screen.


***


## Example


![](https://github.com/JosefMamo12/Ex4/blob/master/Images/WhatsApp%20Image%202022-01-09%20at%2020.36.49.jpeg)

