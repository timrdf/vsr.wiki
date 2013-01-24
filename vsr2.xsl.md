### What is first

* The XSL files that implement vsr2.xsl are documented using [[XSLTdoc]].

### What we will cover

* How to use vsr2grf.sh to convert RDF to OmniGraffle files.
* How to create a new Visual Strategy for particular RDF vocabularies, so that your RDF data can be rendered as OmniGraffle, SVG, or GraphML.

### Let's get to it

[src/vsr2grf.sh]():

```
usage: vsr2grf.sh {pml, owl, rdf, rdf-literal, path/to/some.vsr} {graffle, graphml} [-w] [-od path/to/dir] some.rdf+
```

#### Namespaces

```
vsr/src/xsl/ns/dc-ns.xsl
vsr/src/xsl/ns/ov-ns.xsl
vsr/src/xsl/ns/owl-ns.xsl
vsr/src/xsl/ns/pml-ns.xsl
vsr/src/xsl/ns/prov-ns.xsl
vsr/src/xsl/ns/rl-ns.xsl
vsr/src/xsl/ns/wgs-ns.xsl
```

#### Utilities 

```
/vsr/src/xsl/util
/vsr/src/xsl/util/atoid.xsl
/vsr/src/xsl/util/bestQNameLabelFor.xsl
/vsr/src/xsl/util/nameFactory.xsl
/vsr/src/xsl/util/ns-precedence.xsl
/vsr/src/xsl/util/rtf-function.xsl
/vsr/src/xsl/util/string-if-true.xsl
/vsr/src/xsl/util/string-variables.xsl
/vsr/src/xsl/util/uri.xsl
/vsr/src/xsl/util/xsd-datatype-abbreviations.xsl
```

### What is next