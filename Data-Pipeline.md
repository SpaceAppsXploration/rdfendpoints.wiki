# Data Pipeline

## from technical specification to datastore
1. [constraints](https://github.com/SpaceAppsXploration/rdfendpoints/blob/master/scripts/constraints.py): scientific and engineering constraints _generates_
2. Python objects from [(subsystems) classes](https://github.com/SpaceAppsXploration/rdfendpoints/blob/master/scripts/factory.py) _dumped into_
3. [JSON-LD objects](https://github.com/SpaceAppsXploration/RDFvocab/blob/master/raw/COTS_example.json), _translated into_
4. [N-TRIPLES](https://github.com/SpaceAppsXploration/RDFvocab/blob/master/raw/COTS_triples_example.ntriples), _uploaded_ into
5. Datastore (triples store)

## ...and back
1. Datastore
2. N-TRIPLES retrieved from datastore
3. JSON-LD translated from triples
4. depending on usage:<br/>
REST HYDRA exposing directly the JSON-LD<br/>
Python objects created parsed from JSON-LD
5. REST API, exposing interactions among objects to the front-end



