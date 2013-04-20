These notes are my attempt to stitch together some sanity while [riding the Tinkerpop bull](http://www.naplesnews.com/photos/2010/jun/19/230928/) (http://www.tinkerpop.com).

* Thanks to [Craig Trim](http://www.linkedin.com/in/craigtrim), [Roman Pyzh](https://twitter.com/rpyzh), and [Joshua Shinavier](https://github.com/joshsh) for pointers. 
* The tinkerpop mailing list is [here]( https://groups.google.com/forum/?fromgroups#!forum/gremlin-users). 
* Marko Rodriguez, Peter Neubauer, and Josh Shinavier created TinkerPop in 2009. Now they're a throng of thirteen. 
* Five of them are currently working on a book, TinkerPop in Action.

### Blueprints: The underlying Graph API

Blueprints is the Java API for [Graph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/Graph.html)s. https://github.com/tinkerpop/blueprints/wiki/Code-Examples shows Java code to create and print graphs.

Sesame's [NativeStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e705), [MemoryStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e746), and [SPARQLRepository](http://www.openrdf.org/doc/sesame2/api/org/openrdf/repository/sparql/SPARQLRepository.html) can be manipulated through Blueprints, thanks to Sesame RDF's [Sail interface](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) and Josh's [Blueprints Sail](https://github.com/tinkerpop/blueprints/wiki/Sail-Implementation) implementation in Tinkerpop ([NativeStoreSailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/NativeStoreSailGraph.html), [MemoryStoreSailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/MemoryStoreSailGraph.html), and [SparqlRepositorySailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/SparqlRepositorySailGraph.html), respectively).

If you are interested in performance over large graphs, then check out the supporting backends such as [Titan](https://github.com/thinkaurelius/titan). Also, with the new Blueprints release, there is ThreadedTransactionalGraph interface (see [here](https://github.com/tinkerpop/blueprints/wiki/The-Major-Differences-Between-Blueprints-1.x-and-2.x)), but I am not sure which backends support that. Most TinkerPop Graph implementations are transaction-safe.  You'll know it by virtue of the fact that they implement the [TransactionalGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/TransactionalGraph.html) interface.

[Gephi + Blueprint](https://github.com/datablend/gephi-blueprints-plugin#readme) provides a development environment for a Gephi plugin that allows to import graph data from any Tinkerpop Blueprints-compatible graph implementation.

### Gremlin: Graph traversal language 


Gremlin is a domain specific language (DSL) for traversing property graphs. It runs in an interactive terminal and can be [called from Java](https://github.com/tinkerpop/gremlin/wiki/Using-Gremlin-through-Java). Gremline maps down to Blueprints calls (b/c the JVM is Gremlin's host virtual machine). https://github.com/tinkerpop/gremlin/wiki/Getting-Started discusses download and install. http://gremlindocs.com is a concise reference for Gremlin (with neat recipes section at the end).

Gremlin can handle [splitting and merging traversals](https://github.com/tinkerpop/gremlin/wiki/Split-Merge-Pattern).

### Furnace: Graph algorithms implemented in Blueprints

TinkerPop leans more toward graph navigation/traversal than global graph algorithms ([Ripple](https://github.com/timrdf/DataFAQs/wiki/FAqT-Service-using-Ripple) having been one of the first two TinkerPop projects, along with a distributed computing project called LinkedProcess), but there is a graph algorithms package under development, called [Furnace](https://github.com/tinkerpop/furnace) and has [these algorithms](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms).

Finding connected components and ranking nodes by degree are not among them (but the latter you should be able to accomplish quite easily with a Gremlin query).

Tinkerpop doesn't have any built-in algorithms, but it does provide [a connector](https://github.com/tinkerpop/gremlin/wiki/Using-JUNG) to [JUNG](http://jung.sourceforge.net/doc/index.html), a popular Java graph framework. Tinkerpop group (and others) are working on the Blueprint-native algorithm package called Furnace, which has [a few algorithms already implemented](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms), but not connected components.