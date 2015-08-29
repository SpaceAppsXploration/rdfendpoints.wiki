## SPARQL API

* Retrieve all the planets:
```
/ds?query=SELECT * WHERE { ?planet <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://ontology.projectchronos.eu/astronomy/Planet>. } 
```

* Retrieve all the planetary bodies (satellites)
```
/ds?query=SELECT * WHERE { ?satellites <http://ontology.projectchronos.eu/astronomy/orbitsPlanet> ?planet} 
```

* Retrieve other bodies orbiting Sun
```
/ds?query=SELECT * WHERE{?s <http://ontology.projectchronos.eu/astronomy/orbiting> <http://ontology.projectchronos.eu/solarsystem/Sun>.?s a ?type .FILTER (?type != <http://ontology.projectchronos.eu/astronomy/Planet>)}
```

## REST API

REST interface version 0.1 for components implemented! With some hypermedia flavour also (:

Check these URLs:
* entrypoint: http://rdfendpoints.appspot.com/database/cots/
* by family: http://rdfendpoints.appspot.com/database/cots/Spacecraft_Detector
* single: http://rdfendpoints.appspot.com/database/cots/2545522e7a064d71be00f048c30b6e74

## REST Hypermedia API
* entrypoint: http://rdfendpoints.appspot.com/hypermedia/spacecraft/