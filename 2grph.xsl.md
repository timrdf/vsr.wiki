### What is first


### What we will cover


### Let's get to it!

* [2graffle](#2graffle)
* [2svg.xsl](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graphml.xsl)
* 2graphml.xsl
* 2graphviz.xsl

Set some namespaces:

```
<xsl:transform version="2.0"
   xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
   xmlns:xd="http://www.pnp-software.com/XSLTdoc"
   xmlns="http://graphml.graphdrawing.org/xmlns/graphml"
   xmlns:graphml="http://graphml.graphdrawing.org/xmlns/graphml"
   xmlns:y="http://www.yworks.com/xml/graphml"
   xmlns:xfm="transform namespace"
   xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
<xsl:output method="xml" indent="yes"/>
```

The view-id function determines graphical-side identities of content-side identities.

```
<xsl:function name="vsr:view-id">
   <xsl:param name="id"/>
```

#### 2graffle

[2graffle.xsl](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl) implements the OmniGraffle concrete target graphical format.

* It [captures control](https://github.com/timrdf/vsr/wiki/vsr2.xsl#stage-1-y2-captures-initial-control) of the initial XSL transformation [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L52) (with `<xsl:template match="/">`).
* It [includes a pointer to its GRDDL transformation](https://github.com/timrdf/vsr/wiki/vsr2.xsl#stage-1-y2-captures-initial-control) by inserting a "hidden" graphical element [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L108); a graphic is used to survive "pass-through" editing. A pointer cannot be placed in the top-level document because they do not survive pass through editing with the native application.
* It defines the [[GRDDL]] namespace prefix and includes a pointer to the transformation [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L54). It also puts a pointer to the transformation [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L142) so that it will survive "pass through editing" of the native format.
* It defers to [[vsr2.xsl]] processing [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L154). That processing is responsible for calling the node and edge creation templates that comprise the vsr2grph API. 2graffle.xsl includes [2graffle5.xsl](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl) with [this import statement ](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L38), which provides the implementation for functions:
    * [vsr:view-id](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L27)
    * [template name="node"](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L137)
    * [template name="edge"](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L511)

### What is next