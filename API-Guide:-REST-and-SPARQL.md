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
/ds?query=<everything that orbits the Sun but it's not a planet>
```