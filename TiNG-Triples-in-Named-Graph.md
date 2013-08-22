### What is first

* Our [COLD 2013 paper](COLD 2013 Supplemental Material) provides the use case to revive TiNG.
* [Named graphs that know where they came from](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Named-graphs-that-know-where-they-came-from) ([approach 1](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Named-graphs-that-know-where-they-came-from#mirroring-another-endpoints-named-graph) and [approach 2](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Named-graphs-that-know-where-they-came-from#mirroring-another-csv2rdf4lod-automation-endpoints-named-graph)) is background for how one can access dump files from [Prizms](https://github.com/timrdf/prizms/wiki)' named graphs.
* [Naming sparql service description's sd:NamedGraph](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description's-sd:NamedGraph)


### What we will cover

* RiNG, TiNG, SiNG, PiNG, CiNG
* Making it a versioned dataset JLEE

### Let's get to it

Need to compare seven named graphs that drive http://ieeevis.tw.rpi.edu/search-graphics/v1/tree:
* [lam-2012-evaluations-2-categories](http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories)
* [lam-2012-evaluations-7-scenarios](http://ieeevis.tw.rpi.edu/lam-2012-evaluations-7-scenarios)
* [2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg)
* [7-scenarios/version/2013-Mar-21/source/lodspeakr-basic-menu.svg](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-7-scenarios/version/2013-Mar-21/source/lodspeakr-basic-menu.svg)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle)

First, how to get the data RDF dump of the named graphs that we want?

* The named graphs appear in http://ieeevis.tw.rpi.edu/namedGraphs 
* We want [these](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=select+distinct+%3Fg+where+%7B+graph+%3Fg+%7B%5B%5D+a+%5B%5D%7D+filter%28regex%28str%28%3Fg%29%2C%27vsr-semantic-graphic-search%27%29%29%7D+order+by+%3Fg&format=text%2Fhtml&timeout=0&debug=on) from [all named graphs](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=select+distinct+%3Fg+where+%7B+graph+%3Fg+%7B%5B%5D+a+%5B%5D%7D%7D+order+by+%3Fg&format=text%2Fhtml&timeout=0&debug=on)

`for graph in `cat graphs.csv`; do df-mirror-endpoint.sh --graph $graph http://ieeevis.tw.rpi.edu/sparql ; done`

(still need to wrap this into a VersioneDataset and cache-queries.sh for the graphs (what metadata matters?))

On file system (`find ieeevis.tw.rpi.edu -name "*sd_name"`):

```
ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle.ttl
ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle.ttl.sd_name
ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml.ttl
ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml.ttl.sd_name
c36b17db5117176b70a67fef5410f70d.graphic.ttl
c36b17db5117176b70a67fef5410f70d.graphic.ttl.sd_name
```

new-script.sh *.ttl (or, `find *.ttl | xargs new-script.sh > ../ting.ttl`) :

```
bash-3.2$ ting.sh c36b17db5117176b70a67fef5410f70d.graphic.ttl
```



```
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sd:      <http://www.w3.org/ns/sparql-service-description#> .
@prefix void:    <http://rdfs.org/ns/void#> .

<http://ieeevis.tw.rpi.edu/id/triple/99f6fb6ba82a159ec66b671aa114d2a6>
   a rdf:Statement;
   dcterms:isPartOf <http://ieeevis.tw.rpi.edu/id/named-graph/80f1c94b2396f699244bc09ca627e0bd>;
   # omitting SPO b/c we don't care (yet)
.

<http://ieeevis.tw.rpi.edu/id/named-graph/80f1c94b2396f699244bc09ca627e0bd>
   a sd:NamedGraph;
   sd:name <http://ieeevis.tw.rpi.edu/lam-2012-evaluations-7-scenarios>;
   # sd:graph ...;
   prov:hadLocation <http://ieeevis.tw.rpi.edu/sparql>;
   owl:sameAs <http://ieeevis.tw.rpi.edu/sparql?query=PREFIX+sd%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsparql-service-description%23%3E+CONSTRUCT+%7B+%3Fendpoints_named_graph+%3Fp+%3Fo+%7D+WHERE+%7B+GRAPH+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Flam-2012-evaluations-7-scenarios%3E+%7B+%5B%5D+sd%3Aurl+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsparql%3E%3B+sd%3AdefaultDatasetDescription+%5B+sd%3AnamedGraph+%3Fendpoints_named_graph+%5D+.+%3Fendpoints_named_graph+sd%3Aname+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Flam-2012-evaluations-7-scenarios%3E%3B+%3Fp+%3Fo+.+%7D+%7D>;
.
```



### What is next