These notes are my attempt to stitch together some sanity while [riding the Tinkerpop bull](http://www.naplesnews.com/photos/2010/jun/19/230928/) (http://www.tinkerpop.com). Thanks to [Craig Trim](http://www.linkedin.com/in/craigtrim), [Roman Pyzh](https://twitter.com/rpyzh), and [Joshua Shinavier](https://github.com/joshsh) for pointers.

### Blueprints: The underlying Graph API

Blueprints is the Java graph API. https://github.com/tinkerpop/blueprints/wiki/Code-Examples shows Java code to create and print graphs.

[Gephi + Blueprint](https://github.com/datablend/gephi-blueprints-plugin#readme)

Sesame's [NativeStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e705), [MemoryStore](http://www.openrdf.org/doc/sesame2/2.3.0/users/ch08.html#d0e746), and SPARQLRepository can be manipulated with Blueprints through their Sail interfaces, thanks to the [Blueprints Sail Implementation](https://github.com/tinkerpop/blueprints/wiki/Sail-Implementation).

### Gremlin: A scripting command line interface

Gremlin is a domain specific language (DSL) for traversing property graphs. It runs in an interactive terminal and (I hope) maps down to Blueprints calls. https://github.com/tinkerpop/gremlin/wiki/Getting-Started discusses download and install.

With Tinkerpop stack, you would probably want to code using [Gremlin](https://github.com/tinkerpop/gremlin/wiki), the query language. If are you talking about splitting and merging traversals, then Gremlin can handle [that](https://github.com/tinkerpop/gremlin/wiki/Split-Merge-Pattern). If you are simply interested in performance over large graphs, then seek it from the supporting backends such as [Titan](https://github.com/thinkaurelius/titan).  Also, with the new Blueprints release, there is ThreadedTransactionalGraph interface (see [here](https://github.com/tinkerpop/blueprints/wiki/The-Major-Differences-Between-Blueprints-1.x-and-2.x)), but I am not sure which backends support that. [Gremlindocs](http://gremlindocs.com) is a concise reference for Gremlin (with neat recipes section at the end).

### Furnace: Graph algorithms implemented in Blueprints

Tinkerpop doesn't have any built-in algorithms, but it does provide [a connector](https://github.com/tinkerpop/gremlin/wiki/Using-JUNG) to [JUNG](http://jung.sourceforge.net/doc/index.html), a popular Java graph framework. Tinkerpop group (and others) are working on the Blueprint-native algorithm package called Furnace, which has [a few algorithms already implemented](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms), but not connected components.

