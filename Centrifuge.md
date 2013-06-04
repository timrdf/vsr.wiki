### What is first

* Centrifuge is implemented using [[Tinkerpop]]'s Blueprints Graph API.

### What we will cover

The page describes a graph clustering and layout algorithm.

### Let's get to it

#### Centrifuge implementation

Centrifuge is implemented in the Java package `edu.rpi.tw.visualization.graph.layout.centrifuge` (in [src/java](https://github.com/timrdf/vsr/tree/master/src/java) and [vsr.jar](https://github.com/timrdf/vsr/blob/master/lib/vsr.jar))
* `edu.rpi.tw.visualization.graph.layout.centrifuge.Centrifuge` contains the main method which takes as a single argument the file path to the RDF file containing the [void:Linkset](http://www.w3.org/TR/void/#linkset) assertions.

#### Modeling the Clusters 
How to model the output of the centrifuge clustering algorithm:

```
<http://datahub.io/dataset/dbpedia>
   dcterms:isPartof <component/1>;
.
<http://datahub.io/dataset/linked-crunchbase>
   dcterms:isPartOf <component/1/global-leafs>;
   # The removal of component 1's delegate would always isolate this dataset.
.
<http://datahub.io/dataset/ecco-tcp-linked-data>
   dcterms:isPartOf <component/1/global-leafs>;
.
<http://datahub.io/dataset/normesh>
   dcterms:isPartOf <component/1/6>;
   # A component created by the removal of <component/1>'s delegate.
   # Will connect to two other datasets.
.
```

### What is next

* Apply to Reactome; it's part of bio2rdf