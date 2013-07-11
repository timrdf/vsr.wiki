### What is first

* Vocabulary of Interlinked Data: http://www.w3.org/TR/void
* [[SPO Balance]]

### What we will cover

This page describes how to compute a VoID Linkset description of the Named Graphs summarized by [[SPO Balance]].


### What is next

* VoID Linkset views can be arranged using [[Centrifuge]] graph layout algorithm.

[VoIDLinksetsFromSPOBalance.java](https://github.com/timrdf/vsr/blob/master/src/java/edu/rpi/tw/visualization/overview/linksets/VoIDLinksetsFromSPOBalance.java#L132) uses [ResourcesInSPOBalanceNamedGraphs.java](https://github.com/timrdf/vsr/blob/master/src/java/edu/rpi/tw/data/rdf/sesame/querylets/summary/linksets/ResourcesInSPOBalanceNamedGraphs.java#L38) (which implements [linksets-from-bal.rq](https://github.com/timrdf/vsr/blob/master/query/linksets-from-bal.rq))

```
         ResourcesInSPOBalanceNamedGraphs querylet = new ResourcesInSPOBalanceNamedGraphs(null, pmap);
         QueryletProcessor.processQuery(this.specimenRepository, querylet);
         
         for( Resource dataset : querylet.get().keySet() ) {
            conn.add(dataset, RDF.type, VoID.DATASET,                                       reportR);
            for( Resource dataset2 : querylet.get().keySet() ) {
               conn.add(dataset2, RDF.type, VoID.DATASET,                                   reportR);
               if( !dataset2.equals(dataset) ) {
                  Set<URI> intersection = new HashSet<URI>();
                  intersection.addAll(   querylet.get().get(dataset));
                  intersection.retainAll(querylet.get().get(dataset2));
                  
                  if( intersection.size() > 1 ) {
                     Resource linkset = vf.createBNode();
                     conn.add(dataset, VoID.subset,  linkset,                               reportR);
                     conn.add(linkset, RDF.type,     VoID.Linkset,                          reportR);
                     conn.add(linkset, VoID.target,  dataset,                               reportR);
                     conn.add(linkset, VoID.target,  dataset2,                              reportR);
                     conn.add(linkset, VoID.triples, vf.createLiteral(intersection.size()), reportR);
                  }
               }
            }
            conn.commit();
         }
```