### What is first

* [[vsr2.xsl]] discusses the first half of the vsr2grph visual strategy API.

### What we will cover

This page describes the second half of the vsr2grph visual strategy API, which addresses creating different target concrete graphical formats. The decoupled nature of the vsr2grph API allows visual strategies to be written independent of the target graphical format, and vice versa.

### Let's get to it!

The following illustration shows the minimal coupling between a visual strategy and an implementation for a target concrete graphical format.

<img src="https://raw.github.com/timrdf/vsr/master/doc/diagrams/x2-x2y-2y-pattern.png" alt="2y.xsl flowing to 2x.xsl and back"/>

We have implementations for four target concrete graphical formats. They are shown below sorted from most mature to least.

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
* It [includes a pointer to its GRDDL transformation](https://github.com/timrdf/vsr/wiki/vsr2.xsl#stage-1-y2-captures-initial-control) by inserting a "hidden" graphical element [here](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L108); a graphic is used to survive "pass-through" editing. A pointer cannot be placed in the top-level document because they do not survive pass through editing with the native application (though, we [do it anyway](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L54)).
* It defers to the [custom visual strategy processing](vsr2.xsl) at [this point](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L154). The visual strategy implementation is responsible for walking the input format, determining the visual mapping, and calling the vsr2grph API node and edge creation templates. Any of the seven default visual strategies in [src/xsl/from](https://github.com/timrdf/vsr/tree/master/src/xsl/from) can be used, or a custom visual strategy can be added to suit new visual mappings or new input vocabularies. 2graffle.xsl includes [2graffle5.xsl](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl) with [this import statement ](https://github.com/timrdf/vsr/blob/master/src/xsl/to/2graffle5.xsl#L38) to provide the OmniGraffle implementation for the three vsr2grph API functions:
    * [vsr:view-id](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L27)
    * [template name="node"](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L137)
    * [template name="edge"](https://github.com/timrdf/vsr/blob/master/src/xsl/to/graffle.xsl#L511)

#### Provenance logging during the visualization process

The following functions are called to justify visual mapping decisions. The visual notation on the left is reported in the output log to help debugging (`x` is "explain", `®` is "Resource", `~` is some (known) predicate, `o` is an object (either literal or resource), `A` is some named "action", `^_` is an "attribute-value" of the visual form) .

* **®** : [arriveResource](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L75) 
    * **x®A** : [explainResource(action)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L207) 
    * **x®^_** : [explainResource(property,value)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L272) 
* **®~** : [arriveTriple(s,p)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L158) 
* **®~o** : [arriveTriple(s,p,o)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L116) 
    * **x®~oA** : [explainTriple(action)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L342) 
    * **x®~o^_** : [explainTriple(property,value)](https://github.com/timrdf/vsr/blob/master/src/xsl/util/explain.xsl#L402) 

<img src="https://raw.github.com/timrdf/vsr/master/doc/diagrams/arrive-explain-resource-triple.png" alt="The different arguments to the explain functions"/>

### What is next

* The output of the vsr2grph process enables [[Recovering Data from View]].