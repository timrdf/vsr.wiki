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


```
<http://ieeevis.tw.rpi.edu/triple/99f6fb6ba82a159ec66b671aa114d2a6>
   a rdf:Statement;
   void:inDataset :
```



### What is next