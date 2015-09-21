The triples store (GraphShard) works on Google Datastore NDB and RDF-lib.

## Entities in the GraphShard

### RDF vocabularies 
All the RDF entities described in the vocabularies served by the [ontology server](http://ontology.projectchronos.eu/) are dumped in the GraphShard.

### WebResources 
The urls of webpages stored by the [rdfendpoints crawler](https://github.com/SpaceAppsXploration/rdfendpoints) are also dumped in the GraphShard as entitities of `rdfs:type` > [chronos:webresource](http://ontology.projectchronos.eu/chronos/webresource):
```
GET /data/webresource/<key>
{
    "@id": "http://hypermedia.projectchronos.eu/data/web/webresource/<key>",
    "@type": ["chronos:webresource", "schema:Article"]
}
```
The Hypermedia server API serves N3 formatted representation of the resource. Resource can be of `@type` > `"schema:Article"` for feeds or `"schema:SocialMediaPosting"` for tweets or `"schema:MediaObject"` for links or videos
### Concepts 
The Technical Information concepts in the [taxonomy](http://taxonomy.projectchronos.eu/concepts/c/) are dumped in the GraphShard:
```
GET /data/concept/<label>
{
    "@id": "http://hypermedia.projectchronos.eu/data/web/concept/<label>",
    "@type": "chronos:concept"
}
```
The Hypermedia server API serves N3 formatted representation of the Concept and WebResource.   

### The GraphShard
![GraphShard](https://github.com/SpaceAppsXploration/rdfendpoints/blob/master/documentation/png/GraphShard.png)

### Notes on Implementation

As a rule of thumb, it's advisable to separate data updated by different processes into separate graphs. In this project, keeping vocabulary, concepts (keywords) and crawled content in 3 separate graphs will make it easier to update each. In particular, this allows us to update e.g. the concept graph either by deleting the old one and downloading a new one, or downloading a new one then "switching" to that by changing a reference name. Neither of these would be simple if all data was in the same graph.

RDF (and rdflib) does have a concept of "subgraphs" implemented through the use of "quadruples" but some triple stores or other libraries do not support it (or implement it consistently), so sticking to triples leaves us with more freedom to add libraries in the future.

To access (not write) to 3 graphs in a single operation, rdflib provides the class ```ReadOnlyGraphAggregate```. This basically provides looping over the graphs, e.g.
```
combined_graph = rdflib.graph.ReadOnlyGraphAggregate(vocab_graph, concept_graph, crawled_graph)
for (p, o) in combined_graph.predicate_objects(my_uri_ref):
    do_stuff(p, o)
```
