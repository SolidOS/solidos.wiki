# Developping with RDF
### useful collection of links
- [forum discussion](https://forum.solidproject.org/t/is-rdf-hard/5056/31?u=bourgeoa)
- ontology sources : 
  - [solid-namespace](https://github.com/solid/solid-namespace)
  - ontologies : [where to look](https://forum.solidproject.org/t/is-rdf-hard/5056/9?u=bourgeoa)
  - http/https [W3C blob](https://www.w3.org/blog/2016/05/https-and-the-semantic-weblinked-data/) [solid discussion](https://github.com/solid/solid-namespace/issues/21)

## Working with the store

### Reading from a resource into the store and writing it out
```
const $rdf = require('rdflib');                                                       
const store = $rdf.graph();                                                           
const fetcher = $rdf.fetcher(store);                                                  
const uri = 'https://jeffzucker.solidcommunity.net/profile/card';                     
const node = $rdf.sym(uri);                                                           

(async ()=>{                                                                          
  await fetcher.load( uri );                                                          
  console.log( $rdf.serialize(node,store,'text/turtle') );                            
})();
```

### Print-out store content
```
const $rdf = require('rdflib');                                                       
const store = $rdf.graph();                                                           
const fetcher = $rdf.fetcher(store);                                                  
const uri = 'https://example.com';                                                    
const node = $rdf.sym(uri);                                                           
const ns = $rdf.Namespace(uri+'#');                                                   

(async ()=>{                                                                          
  store.add( ns('A'), ns('B'), ns('C'), node )                                        
  console.log( $rdf.serialize(node,store,'text/turtle') );                            
})();
```
