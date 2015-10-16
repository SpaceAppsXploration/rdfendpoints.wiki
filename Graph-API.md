__Objective__: to serve partial graphs from the triple store in JSON-LD format.

__Operations Required__: 
A. query a node: web resource, keyword, entity using the SPARQL endpoint (`/sparql?query=`)
B. return the node object and its neighbouring nodes

__URIs__:
* `endpoint/list`: a list of starting nodes
* `endpoint/<id>`: A -> B