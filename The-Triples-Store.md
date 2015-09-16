The triples store (GraphShard) works on Google Datastore NDB and RDF-lib.

## Entities in the triples store

### RDF vocabularies 
all the vocabularies served by the [ontology server](http://ontology.projectchronos.eu/)

### WebResources 
the urls of webpages stored in the app are also dumped in the GraphShard as [chronos:webresource](http://ontology.projectchronos.eu/chronos/webresource):
```
{
    "@id": "http://hypermedia.projectchronos.eu/data/web/webresource/<key>",
    "@type": "chronos:webresource"
}
```
The Hypermedia server API serves N3 formatted representation of the resource.  
### Concepts 
the concepts in the [taxonomy](http://taxonomy.projectchronos.eu/concepts/c/) are dumped in the GraphShard:
```
{
    "@id": "http://hypermedia.projectchronos.eu/data/web/concept/<label>",
    "@type": "chronos:concept"
}
```
The Hypermedia server API serves N3 formatted representation of the Concept and WebResource.   

### The GraphShard
![GraphShard](https://github.com/SpaceAppsXploration/rdfendpoints/blob/master/documentation/png/GraphShard.png)
