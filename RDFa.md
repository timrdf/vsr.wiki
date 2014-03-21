The go-to reference <http://www.w3.org/TR/rdfa-syntax/#rdfa-attributes>.

Use [rapper](http://librdf.org/raptor/) or <http://www.w3.org/2007/08/pyRdfa/> to validate and extract.

e.g., a modified version of <http://nitrd.gov/open/> (`-g` guess `-o` output turtle syntax `-I` use a base URI):
```
rapper -g -o turtle -I http://nitrd.gov/open/ open.html.tidy.rdfa > open.html.tidy.rdfa.ttl
```

The right DOCTYPE:

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML+RDFa 1.0//EN"
 "http://www.w3.org/MarkUp/DTD/xhtml-rdfa-1.dtd">
```

Encode RDF prefixes as XML namespaces; you can then use CURIEs in your RDFa values.

```
<html xmlns:dcterms="http://purl.org/dc/terms/" xmlns="http://www.w3.org/1999/xhtml" lang="en" xml:lang="en">
```



(Note: This continues from [csv2rdf4lod-automation](https://github.com/timrdf/csv2rdf4lod-automation/wiki)'s [Reconstructing a conversion into an RDFa table](https://github.com/timrdf/csv2rdf4lod-automation/wiki/Reconstructing-a-conversion-into-an-RDFa-table).)

Jan 2014: RDFa extractor available as a service: http://getschema.org/rdfaliteextractor/about. Check http://getschema.org for examples. 

http://schema.org/docs/schema_org_rdfa.html