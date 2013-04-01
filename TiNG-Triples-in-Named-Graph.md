### What is first

* [Naming sparql service description's sd:NamedGraph](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Naming-sparql-service-description's-sd:NamedGraph)

### What we will cover

### Let's get to it

Need to compare seven named graphs that drive http://ieeevis.tw.rpi.edu/search-graphics/v1/tree:
* [lam-2012-evaluations-2-categories](http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories)
* [lam-2012-evaluations-7-scenarios](http://ieeevis.tw.rpi.edu/lam-2012-evaluations-7-scenarios)
* [2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg)
* [7-scenarios/version/2013-Mar-21/source/lodspeakr-basic-menu.svg](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-7-scenarios/version/2013-Mar-21/source/lodspeakr-basic-menu.svg)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml)
* [ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle)

First, how to get the data without cheating?

* http://ieeevis.tw.rpi.edu/namedGraphs doesn't list the graphic named graphs. Didn't use pvload; hacked a bash for loop on vload.

Have a mirror-endpoint that benefits from pvload, but that's useless since we hacked the graph loads.

(magic gets me the files)

file system:

```
ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle.ttl
ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle.ttl.sd_name
ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml.ttl
ScenarioPaperopencodingcleancopy.txt.xml.ttl.graphml.ttl.sd_name
```

new-script.sh *.ttl (or, `find *.ttl | xargs new-script.sh > ../ting.ttl`) :

```
while [ $# -gt 0 ]; do
   file="$1"
   if [[ -e $file ]]; then 
      if [[ -e $file.sd_name ]]; then
         # 
         hash=`md5.sh -qs $spo`
         echo $CSV2RDF4LOD_BASE_URI/triple/$hash

      fi
   fi
done
```


`md5.sh -qs http://ieeevis.tw.rpi.edu/sparql => c61001101192882645af4eb05fc63150`

```
@prefix rdf:     <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix sd:      <http://www.w3.org/ns/sparql-service-description#> .
@prefix void:    <http://rdfs.org/ns/void#> .

<http://ieeevis.tw.rpi.edu/id/triple/99f6fb6ba82a159ec66b671aa114d2a6>
   a rdf:Statement;
   dcterms:isPartOf <http://ieeevis.tw.rpi.edu/sparql?query=PREFIX%20sd%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsparql-service-description%23%3E%20CONSTRUCT%20%7B%20%3Fendpoints_named_graph%20%3Fp%20%3Fo%20%7D%20WHERE%20%7B%20GRAPH%20%3Chttps%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki%2FNaming-sparql-service-description%2527s-sd%253ANamedGraph%3E%20%7B%20%5B%5D%20sd%3Aurl%20%3Chttp%3A%2F%2Flogd.tw.rpi.edu%3A8890%2Fsparql%3E%3B%20sd%3AdefaultDatasetDescription%20%5B%20sd%3AnamedGraph%20%3Fendpoints_named_graph%20%5D%20.%20%3Fendpoints_named_graph%20sd%3Aname%20%3Chttps%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki%2FNaming-sparql-service-description%2527s-sd%253ANamedGraph%3E%3B%20%3Fp%20%3Fo%20.%20%7D%20%7D>;
   # omitting SPO b/c we don't care (yet)
.

<http://ieeevis.tw.rpi.edu/sparql?query=PREFIX%20sd%3A%20%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fsparql-service-description%23%3E%20CONSTRUCT%20%7B%20%3Fendpoints_named_graph%20%3Fp%20%3Fo%20%7D%20WHERE%20%7B%20GRAPH%20%3Chttps%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki%2FNaming-sparql-service-description%2527s-sd%253ANamedGraph%3E%20%7B%20%5B%5D%20sd%3Aurl%20%3Chttp%3A%2F%2Flogd.tw.rpi.edu%3A8890%2Fsparql%3E%3B%20sd%3AdefaultDatasetDescription%20%5B%20sd%3AnamedGraph%20%3Fendpoints_named_graph%20%5D%20.%20%3Fendpoints_named_graph%20sd%3Aname%20%3Chttps%3A%2F%2Fgithub.com%2Ftimrdf%2Fcsv2rdf4lod-automation%2Fwiki%2FNaming-sparql-service-description%2527s-sd%253ANamedGraph%3E%3B%20%3Fp%20%3Fo%20.%20%7D%20%7D>
   a sd:NamedGraph;
   sd:name <foo>;
   sd:graph :some-abstract-graph;
   prov:hadLocation <http://ieeevis.tw.rpi.edu/id/sd-service/c61001101192882645af4eb05fc63150>
.
```



### What is next