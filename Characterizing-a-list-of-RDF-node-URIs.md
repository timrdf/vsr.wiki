### What is first

* https://github.com/timrdf/csv2rdf4lod-automation/wiki/Finding-LinkSets-among-Linked-Data-Bubbles

### What we will cover

How informative can we make a very large list of RDF node URIs (really, rdfs:Resources and owl:Things)? Consider what we can do WITHOUT any edges between the nodes, having instead only the hierarchically-named nodes. URI design encourages semantics "between the edges", so what techniques can we use to benefit from well-designed URIs?

For example, how would you tackle a list of [1,061,789 RDF nodes](http://healthdata.tw.rpi.edu/source/healthdata-tw-rpi-edu/file/cr-full-dump/version/latest/conversion/healthdata-tw-rpi-edu-cr-full-dump-latest.ttl.gz)? What about them would you want to know, to start to make sense of the ones you care about? What could you do **without** the triples that relate them? [This](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py) implements a [FAqT Service](https://github.com/timrdf/DataFAQs/wiki/FAqT-Service) to determine some of the characteristics below:

* Sort them lexiographically.

#### Context free characteristics 

* [What protocol do they use](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L75)?
    * e.g. `http`, `di`, `file`, `ftp`, `tag`, `urn`
* [What domain are they in](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L80)?
    * e.g. `http://aspe.hhs.gov`, `http://blast.ncbi.nlm.nih.gov`, `change.CSV2RDF4LOD_BASE_URI.in-source-me.sh.localhost`, `http://code.google.com`, `http://dbpedia.org`, `http://logd.tw.rpi.edu`, `http://purl.bioontology.org`
* Does it have a [file extension](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L100)? Does it [end in a hash](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L127)? Does it [end in a slash](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L125)?
* [How long is the URI](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L71)? How [many slash steps](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/faqt/naming/between-the-edges.py#L210) does it have?

#### Contextual characteristics

* Does it [not] contain the string "thing_"? If so, it is likely to be a raw conversion from csv2rdf4lod. (Similarly for other tools)
* Does it [not] contain the string "hospital-compare"? If so, it is likely part of a particular dataset.

#### Relative characteristics 

* How many times does it occur in the list?
* Look at the URI as a tree, how many total occurrences of each step of how many distinct values?
* Sort them lexiographically and plot their lengths from small to large. Darken repeated URIs according to their frequency of occurrence. Highlight the points of high length derivative. Determine clusters of lengths and notice when they break.

This would be wavy if it were a steam graph because there is only one value 'provider' and more than one value a couple steps below it (e.g. {231313, 231314} and {'owner', 'telephone'}):

```
<http://purl.org/twc/health/source/hub-healthdata-gov/provider/231313/owner>
<http://purl.org/twc/health/source/hub-healthdata-gov/provider/231313/telephone>
<http://purl.org/twc/health/source/hub-healthdata-gov/provider/231314/address>
<http://purl.org/twc/health/source/hub-healthdata-gov/provider/231314/owner>
```

* Does it have an "extension[less]" pair? e.g. <http://purl.org/twc/health/void> and
<http://purl.org/twc/health/void.ttl>
* Does it group frag identifiers? e.g. <http://purl.org/twc/id/machine/lebot/MacBookPro6_2 <http://purl.org/twc/id/machine/lebot/MacBookPro6_2#lebot>
* What is its HTTP response [for Accept = rdf]?

### BTE vocabulary

Between The Edges RDF vocabulary prefix [bte](http://prefix.cc/bte): http://purl.org/twc/vocab/between-the-edges/ ([OWL](https://github.com/timrdf/DataFAQs/blob/master/ontology/between-the-edges.owl)):

* bte:RDFNode rdfs:subClassOf rdfs:Resource .
* bte:BTENode rdfs:subClassOf bte:RDFNode .
* bte:broader rdfs:subPropertyOf skos:broader .
* btw:HashURI contains a `#` character.
    * bte:HashEndURI rdfs:subClassOf bte:HashURI .(have `#` at end)
* bte:SlashURI owl:disjointWith btw:HashURI .
    * bte:SlashEndURI rdfs:subClassOf bte:SlashURI . (have slash at the end)
* bte:Domain rdfs:subClassOf btw:RDFNode .
    * bte:DotGov rdfs:subClassOf bte:Domain .
    * bte:Purl
* bte:HTTPURI, bte:MailToURI, bte:TagURI, bte:URN, bte:DiURI

For the PrefixTree FileFormat, see https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges#prefixtree


### What is next

* [BTE Between The Edges](https://github.com/timrdf/DataFAQs/wiki/BTE-Between-The-Edges) at DataFAQs wiki
* Our notes on summarizing the [Billion Triples Challenge](https://github.com/timrdf/DataFAQs/wiki/Billion-Triples-Challenge) use some techniques to summarize lists of URIs.