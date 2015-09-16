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
