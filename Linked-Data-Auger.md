In our [COLD 2013 paper](https://github.com/timrdf/ieeevis/wiki/COLD-2013-Supplemental-Material), we pointed to some future work for better techniques for crawling linked data:

> In the example and
> demonstration presented in this paper, the property paths that we used in the deref function were
> determined manually using a relatively comprehensive understanding of the data that would be
> collected. To fully leverage Linked Data foraging in less controlled environments, more powerful
> techniques are required to 1) provide context-free overview+detail of arbitrary RDF data that has
> been accumulated and 2) empower the analyst to steer and throttle the automated foraging. 

We gave an example related to limiting which domains were crawled:

> For example, one forage execution from our demonstration retrieved Linked Data from the dx.doi.org
> domain. Although this provided valuable bibliographic information that could be used in related
> analyses, it was ancillary for the current task, invoked their servers unnecessarily, and cluttered
> the accumulated data. It will therefore be important in the future to control not only what kind of
> data should be accumulated, but also from where (or, correspondingly, from whom).

### Related work

* [SQUIN](http://squin.sourceforge.net/index.shtml)