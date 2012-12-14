### What is first

* RDF graphs

### What we will cover

This page outlines the general patterns that have emerged while trying to visualize different types of RDF graphs.

### Let's get to it!

#### Blacklisted {predicates, objects}

If a predicate `?p` is **blacklisted**, then no triple using the predicate will be depicted.

`if ?s ?p ?o and ?p a vsr:Blacklisted then not(?v ov:depicts [ :s ?s; :p ?p; :o ?o ])`


If a resource `?o` is **object-blacklisted**, then no triple using the resource as an object will be depicted.

`if ?s ?p ?o and ?o a vsr:Blacklisted then not(?v ov:depicts [ :s ?s; :p ?p; :o ?o ])`

### What is next