Thanks to [Craig Trim](http://www.linkedin.com/in/craigtrim) and [Roman Pyzh](https://twitter.com/rpyzh) and [Joshua Shinavier](https://github.com/joshsh) for pointers about Tinkerpop.

https://github.com/tinkerpop/gremlin/wiki/Getting-Started discusses download and install.

http://www.tinkerpop.com/

Tinkerpop doesn't not have any built-in algorithms, but it does provide [a connector to Jung](https://github.com/tinkerpop/gremlin/wiki/Using-JUNG), a popular Java graph framework (docs [here](http://jung.sourceforge.net/doc/index.html)). Tinkerpop group (and others) are working on the Blueprint-native algorithm package called Furnace, which has [a few algorithms already implemented](https://github.com/tinkerpop/furnace/tree/master/src/main/java/com/tinkerpop/furnace/algorithms), but not the one that gives you connected components. Just wondering, for a simplicity sake, can't you just assume that the graph is a connected one?