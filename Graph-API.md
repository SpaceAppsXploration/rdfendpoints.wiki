### Objective: 
to serve partial graphs from the triple store in JSON-LD format.

### Operations Required:
<u>_A._ query a node</u>: web resource, keyword, entity using the SPARQL endpoint (`/sparql?query=`)

<u>_B._ return the node</u> object and its neighbouring nodes

### URIs:
* `endpoint/list`: a list of starting nodes
* `endpoint/<id>`: perform _A_ and _B_