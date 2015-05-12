### What is first

* [Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms) provides csv2rdf4lod-automation, SPARQL endpoint, and metadata
* The provenance uses the organizing principles from [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name)
* [[vsr2.xsl]] implements the provenance capture.
* The technique described on this page is also discussed in our [COLD 2013 submission](https://github.com/timrdf/ieeevis/wiki/COLD-2013-Supplemental-Material).
* Ashley Clark's [very nice discussion about provenance in XSL](http://hdl.handle.net/2142/34679).
* Jun Zhao's and Jeni Tennison's [OPMV XSLT Module](http://open-biomed.sourceforge.net/opmv/ns-20101006.html#sec-module).
    * [more documentation](https://code.google.com/p/opmv/wiki/GuideOfXsltModule)
    * [vocab ns](http://prefix.cc/xslopm)

### What we will cover


### Let's get to it!

* [Install Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms) on a fresh VM, backed by the [ieeevis](https://github.com/timrdf/ieeevis) github repo.

```
prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --my-email timrdf@gmail.com --proj-user ieeevis --repos git@github.com:timrdf/ieeevis.git --upstream-ckan --our-base-uri http://aquarius.tw.rpi.edu/projects/ieeevis --our-source-id tw-rpi-edu --our-datahub-id twc-ieeevis
```

* Retrieve [some RDF](http://dig.csail.mit.edu/2008/webdav/timbl/foaf.rdf), situating it within an "[SDV organization](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-process-phase:-name)"
    * [cr-dcat-retrieval-url.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-dcat-retrieval-url.sh) (and commit the access metadata)
        * `lebot@ieeevis:~/prizms/ieeevis/data/source$ cr-dcat-retrieval-url.sh tbl-foaf http://dig.csail.mit.edu/2008/webdav/timbl/foaf.rdf`
        * `git add -f dig-csail-mit-edu/tbl-foaf/access.ttl`
        * `git commit -m 'tbl foaf access.ttl'; git push`
    * pull repo as ieeevis
    * [cr-retrieve.sh](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/cr-retrieve.sh) according to the dcat access metadata.
        * `ieeevis@ieeevis:~/prizms/ieeevis/data/source$ git pull; cr-retrieve.sh -w --skip-if-exists`
* Invoke [vsr2grf.sh](https://github.com/timrdf/vsr/tree/master/bin/vsr2grf.sh) for **{rdf, custom}** visual strategy x **{graffle, svg, graphml}** target formats
    * If invoked from within a [conversion cockpit](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Conversion-cockpit), feed the [dataset URI](cr-dataset-uri.sh) in to the transform.
    * Feed `VSR_PROVENANCE` in to the transform. (`export VSR_PROVENANCE=true`)
    * Logging is set up, populated, then tore down within XSL at:
        * [log:new($visual-artifact-uri)](https://github.com/timrdf/vsr/blob/master/src/xsl/from/rdf2.xsl#L118) will [instantiate a Java instance](Invoking Java from XSLT using saxonb9 1 0 8j) of class [xmlns:log="java:edu.rpi.tw.visualization.log.VisualizationDecisions"](https://github.com/timrdf/vsr/blob/master/src/xsl/from/rdf2.xsl#L21)
        * Strategy handlers first report their **arrival** upon a subject or triple:
            * [acv:arriveResource($owl:sameAs,$resource,$deferrer)](https://github.com/timrdf/vsr/blob/master/src/xsl/from/rdf2.xsl#L299)
        * Strategy handlers then report their **decision** about the subject or triple:
            * [acv:explainResource($resource,$owl:sameAs,'vsr:NotRenderVisualElement','$visual-form-uri','$already-created and !$should-relax-by-ns')](https://github.com/timrdf/vsr/blob/master/src/xsl/from/rdf2.xsl#L320)
        * [log:export($log)](https://github.com/timrdf/vsr/blob/master/src/xsl/from/rdf2.xsl#L267) flushes the Java instance's [log to a dump file](https://github.com/timrdf/vsr/blob/master/src/java/edu/rpi/tw/visualization/log/VisualizationDecisions.java#L737).
    * If logging is enabled, disable xsl:messages in the [explain.xsl](https://github.com/timrdf/vsr/tree/master/src/xsl/util/explain.xsl) functions.
    * add finish() to vsr2.xsl and dump Sesame repository to stderr (instead of to sesame server).
    * add log calls for edge and node invocations; review arrive/explain log calls.
    * review graphic element annotations
    * Rerun with different visual strategies
    * Rerun vsr2grf.sh to different concrete target graphical formats:
        * [graffle](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl)
        * [svg](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2svg.xsl) 
        * [graphml](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graphml.xsl)
        * [graphviz](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graphviz.xsl)
   * Publish files to the web (e.g. [foaf.rdf.graffle](http://aquarius.tw.rpi.edu/projects/ieeevis/source/dig-csail-mit-edu/file/tbl-foaf/version/2011-Feb-01/manual/foaf.rdf.graffle))
        * `cr-ln-to-www-root.sh source/foaf.rdf* manual/foaf.rdf.graffle*`
   * [aggregate-source-rdf](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/aggregate-source-rdf.sh) into SPARQL endpoint.
        * `aggregate-source-rdf.sh source/foaf.rdf.pml.ttl manual/foaf.rdf.graffle.prov.ttl`
   * publish graffle/svg/graphml file to www - make sure its location is referenced in the provenance.

```
ieeevis@ieeevis:~/prizms/ieeevis/data/source/dig-csail-mit-edu/tbl-foaf/version/2011-Feb-01$ vsr2grf.sh rdf graffle -w -od manual source/foaf.rdf
```

<a href="https://github.com/timrdf/vsr/blob/master/doc/diagrams/arrive-explain-resource-triple.png">
<img src="https://raw.githubusercontent.com/timrdf/vsr/master/doc/diagrams/arrive-explain-resource-triple.png"/>
</a>

The OmniGraffle file know what contents it is visualizing:

```
bash-3.2$ vsr2grf.sh rdf graffle -w http://dig.csail.mit.edu/2008/webdav/timbl/foaf.rdf; grddl.sh foaf.rdf.graffle | grep "depicts>"
Transforming foaf.rdf to ./foaf.rdf.graffle
   <http://open.vocab.org/terms/depicts> <http://creativecommons.org/licenses/by-nc/3.0/>;
   <http://open.vocab.org/terms/depicts> <http://xmlns.com/foaf/0.1/PersonalProfileDocument>;
   <http://open.vocab.org/terms/depicts> <http://www.w3.org/People/Berners-Lee/card#i>;
   <http://open.vocab.org/terms/depicts> <http://xmlns.com/foaf/0.1/Person>;
   <http://open.vocab.org/terms/depicts> <http://www.koalie.net/foaf.rdf>;
   <http://open.vocab.org/terms/depicts> <http://www.grorg.org/dean/foaf.rdf>;
   <http://open.vocab.org/terms/depicts> <http://www.grorg.org/dean/>;
   <http://open.vocab.org/terms/depicts> "mailto:dean@w3.org";
```


* SPARQL query for all vsr:Graphic in http://aquarius.tw.rpi.edu/projects/ieeevis/sparql and download the files.
    * [GRDDL](Recovering Data from View) the files to produce new RDF graphs. (TODO: #timestamp the originating visual element and specialize the original)
        * [graffle](https://github.com/timrdf/vsr/blob/master/src/xsl/grddl/graffle.xsl)
        * [svg](https://github.com/timrdf/vsr/blob/master/src/xsl/grddl/svg.xsl)
        * [graphml](https://github.com/timrdf/vsr/blob/master/src/xsl/grddl/graphml.xsl)
        * [graphviz](https://github.com/timrdf/vsr/blob/master/src/xsl/grddl/graphviz.xsl)
    * [aggregate-source-rdf](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/aggregate-source-rdf.sh) into SPARQL endpoint.
    * SPARQL query for all depicted resources, and dereference them all. Publish as new dataset, which is a superset of the visualization derived datasubset.

### What is next

* [[vsr2.xsl]]