The go-to reference <http://www.w3.org/TR/rdfa-syntax/#rdfa-attributes>.

Use [rapper](http://librdf.org/raptor/) or <http://www.w3.org/2007/08/pyRdfa/> to validate and extract.

e.g., a modified version of <http://nitrd.gov/open/> (`-g` guess `-o` output turtle syntax `-I` use a base URI):
```
rapper -g -o turtle -I http://nitrd.gov/open/ open.html.tidy.rdfa > open.html.tidy.rdfa.ttl
```