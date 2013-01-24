### What is first

* The XSL files that implement vsr2.xsl are documented using [[XSLTdoc]].

### What we will cover

* How to use vsr2grf.sh to convert RDF to [OmniGraffle](http://www.omnigroup.com/products/omnigraffle/) files.
* How to create a new Visual Strategy for particular RDF vocabularies, so that your RDF data can be rendered as OmniGraffle, [SVG](http://www.w3.org/Graphics/SVG/), or ([yED](http://www.yworks.com/en/products_yed_about.html)-flavored) GraphML.

### Let's get to it

[src/vsr2grf.sh]():

```
bash-3.2$ vsr2grf.sh --help
usage: vsr2grf.sh {pml, owl, rdf, rdf-literal, path/to/some.vsr} {graffle, graphml} [-w] [-od path/to/dir] some.rdf+

bash-3.2$ curl -sLO http://dig.csail.mit.edu/2008/webdav/timbl/foaf.rdf

bash-3.2$ vsr2grf.sh rdf graffle -w foaf.rdf 
Transforming foaf.rdf to ./foaf.rdf.graffle

bash-3.2$ head foaf.rdf.graffle 
<plist version="1.0">
   <dict>
      <key>ActiveLayerIndex</key>
      <integer>0</integer>
      <key>ApplicationVersion</key>
      <array>
         <string>com.omnigroup.OmniGrafflePro</string>
```

#### Implementation

[[XSLTDoc]] is at `vsr/doc/xsltdoc/index.html`

#### Namespaces

These files just contain variables for all terms in a variety of vocabularies.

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

Some utilities that the "to" and "from" scripts use.

```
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

#### Existing Visual Strategies


The following two implement a verbatim visual strategy and a relatively naive abbreviated visual strategy, respectively.

```
/vsr/src/xsl/from/rdf2.xsl
/vsr/src/xsl/from/rdf-abbrev.xsl
```

These implement a variety of visual strategies. They all depend on the previous two.

```
/vsr/src/xsl/from/owl2.xsl
/vsr/src/xsl/from/pml.vsr.xsl
/vsr/src/xsl/from/prov.vsr.xsl
```

#### Target graphical systems

```
/vsr/src/xsl/to/2graffle5.xsl (depends on /vsr/src/xsl/to/graffle.xsl)
/vsr/src/xsl/to/2graphml.xsl 
```

### What is next