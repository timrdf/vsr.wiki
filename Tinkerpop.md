These notes are my attempt to stitch together some sanity while [riding the Tinkerpop bull](http://www.naplesnews.com/photos/2010/jun/19/230928/) (http://www.tinkerpop.com).

* Thanks to [Craig Trim](http://www.linkedin.com/in/craigtrim), [Roman Pyzh](https://twitter.com/rpyzh), and [Joshua Shinavier](https://github.com/joshsh) for pointers. 
* The tinkerpop mailing list is [here]( https://groups.google.com/forum/?fromgroups#!forum/gremlin-users). 
* Marko Rodriguez, Peter Neubauer, and Josh Shinavier created TinkerPop in 2009. Now they're a throng of thirteen. 
* Five of them are currently working on [The TinkerPop Book](http://www.tinkerpopbook.com).

### Blueprints: The underlying Graph API

Blueprints is the Java API for [Graph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/Graph.html)s. https://github.com/tinkerpop/blueprints/wiki/Code-Examples shows Java code to create and print graphs.

Sesame's [NativeStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e705), [MemoryStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e746), and [SPARQLRepository](http://www.openrdf.org/doc/sesame2/api/org/openrdf/repository/sparql/SPARQLRepository.html) can be manipulated through Blueprints, thanks to Sesame RDF's [Sail interface](http://www.openrdf.org/doc/sesame2/api/org/openrdf/sail/Sail.html) and Josh's [Blueprints Sail](https://github.com/tinkerpop/blueprints/wiki/Sail-Implementation) implementation in Tinkerpop ([NativeStoreSailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/NativeStoreSailGraph.html), [MemoryStoreSailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/MemoryStoreSailGraph.html), and [SparqlRepositorySailGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/impls/sail/impls/SparqlRepositorySailGraph.html), respectively).

If you are interested in performance over large graphs, then check out the supporting backends such as [Titan](https://github.com/thinkaurelius/titan). Also, with the new Blueprints release, there is ThreadedTransactionalGraph interface (see [here](https://github.com/tinkerpop/blueprints/wiki/The-Major-Differences-Between-Blueprints-1.x-and-2.x)), but I am not sure which backends support that. Most TinkerPop Graph implementations are transaction-safe.  You'll know it by virtue of the fact that they implement the [TransactionalGraph](http://www.tinkerpop.com/docs/javadocs/blueprints/2.3.0/com/tinkerpop/blueprints/TransactionalGraph.html) interface.

[Gephi + Blueprint](https://github.com/datablend/gephi-blueprints-plugin#readme) provides a development environment for a Gephi plugin that allows to import graph data from any Tinkerpop Blueprints-compatible graph implementation.

### Choosing a Blueprints backend

As far as Titan goes, it will be Roman's backend of choice for his work. In previous work, he used Tinkergraph for small stuff and neo4j db for the larger datasets. One thing about Titan is that it has its [limitations](https://github.com/thinkaurelius/titan/wiki/Titan-Limitations). Before, the list of temporary limitations was longer, so it was a pleasant surprise to see it shrink.

There is also an interesting project called Faunus for Hadoop-powered graph analytics and breadth-first version of Gremlin. Have a look.

### Gremlin: Graph traversal language 


Gremlin is a domain specific language (DSL) for traversing property graphs. It runs in an interactive terminal and can be [called from Java](https://github.com/tinkerpop/gremlin/wiki/Using-Gremlin-through-Java). Gremline maps down to Blueprints calls (b/c the JVM is Gremlin's host virtual machine). https://github.com/tinkerpop/gremlin/wiki/Getting-Started discusses download and install. http://gremlindocs.com is a concise reference for Gremlin (with neat recipes section at the end).

Gremlin can handle [splitting and merging traversals](https://github.com/tinkerpop/gremlin/wiki/Split-Merge-Pattern).

```
    g.V.sideEffect{print(it.bothE.count())}
```

### Furnace: Graph algorithms implemented in Blueprints

TinkerPop leans more toward graph navigation/traversal than global graph algorithms ([Ripple](https://github.com/timrdf/DataFAQs/wiki/FAqT-Service-using-Ripple) having been one of the first two TinkerPop projects, along with a distributed computing project called LinkedProcess), but there is a graph algorithms package under development, called [Furnace](https://github.com/tinkerpop/furnace) and has [these algorithms](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms).

Finding connected components and ranking nodes by degree are not among them (but the latter you should be able to accomplish quite easily with a Gremlin query).

Tinkerpop doesn't have any built-in algorithms, but it does provide [a connector](https://github.com/tinkerpop/gremlin/wiki/Using-JUNG) to [JUNG](http://jung.sourceforge.net/doc/index.html), a popular Java graph framework. Tinkerpop group (and others) are working on the Blueprint-native algorithm package called Furnace, which has [a few algorithms already implemented](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms), but not connected components.

### Tinkerpop + RDF

Just to clarify the Blueprints + RDF situation, it is actually multi-faceted.  On the one hand, there is the Sail implementation:

 https://github.com/tinkerpop/blueprints/wiki/Sail-Implementation

This is Graph implementation which wraps any Sesame Sail implementation.  It is relatively simple, and its purpose is to allow you to treat RDF-based data sources such as triple stores as Blueprints graphs.

The exact inverse of the Sail implementation is PropertyGraphSail:

 https://github.com/tinkerpop/blueprints/wiki/PropertyGraphSail-Ouplementation

PropertyGraphSail is a Sail implementation which wraps any Blueprints Graph implementation.  Its purpose is to allow you to treat Blueprints graphs as RDF data sources -- it gives you a RDF triples -based view of any graph.

Separate from both of the above tools is Blueprints Sail, aka GraphSail, aka the Sail Ouplementation:

 https://github.com/tinkerpop/blueprints/wiki/Sail-Ouplementation

GraphSail makes any of a number of compatible graph databases, such as TinkerGraph, Neo4j, OrientDB, Datomic, and Titan, into RDF triple stores.  If you layer GraphSail on top of a fresh Neo4j instance, for example, you can start putting RDF data into the Neo4j graph, and subsequently issue SPARQL queries to retrieve your data, serve it up as Linked Data, export it as an N-Quads, dump etc.

### What is next

* We implemented [[Centrifuge]] using Blueprints.
* [blog post](https://notebooks.dataone.org/pbase/week-4-more-on-cypher-queries-and-its-comparison-with-other-graph-query-languages/#comment-2161) about querying provenance in Gremlin vs. Neo4j's Cypher query language.