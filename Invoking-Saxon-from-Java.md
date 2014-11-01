### What is first

* [Rubber, meet road](https://github.com/timrdf/vsr/wiki#rubber-meet-road)
* [[Recovering Data from View]]

### What we will cover

This page describes how to apply [grddl.xsl](https://github.com/timrdf/csv2rdf4lod-automation/blob/master/bin/util/grddl.xsl) to an arbitrary (XML) file ([e.g.](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle)) within a Java application.

### Let's get to it

#### Saxon 9.5 HE (2013)

* [Download](https://sourceforge.net/projects/saxon/files/Saxon-HE/9.5/saxonHE9-5-1-1J.zip/download) -- see example code `S9APIExamples.java`
* [Using s9api for Transformations](http://www.saxonica.com/documentation/index.html#!using-xsl/embedding/s9api-transformation) outlines the steps:
    * create new [net.sf.saxon.s9api.Processor](http://www.saxonica.com/documentation/index.html#!javadoc/net.sf.saxon.s9api/Processor)(false) (not licensed)
    * `XsltCompiler compiler = processor.newXsltCompiler()` to create a [XsltCompiler](http://www.saxonica.com/documentation/index.html#!javadoc/net.sf.saxon.s9api/XsltCompiler)
    * `XsltCompiler.`[compile](http://www.saxonica.com/documentation/index.html#!javadoc/net.sf.saxon.s9api/XsltCompiler@compile)`(`[StreamSource](http://docs.oracle.com/javase/1.5.0/docs/api/javax/xml/transform/stream/StreamSource.html)`)` to produce an [XsltExecutable](http://www.saxonica.com/documentation/index.html#!javadoc/net.sf.saxon.s9api/XsltExecutable).
   * [StreamSource](http://docs.oracle.com/javase/1.5.0/docs/api/javax/xml/transform/stream/StreamSource.html) can be instantiate using "the usual", i.e. File, InputStream, Reader, and URL.

#### Circa 2006

* http://p2p.wrox.com/xslt/45913-calling-saxon-java-program.html

### What is next

* [[Invoking Java from XSLT using saxonb9 1 0 8j]]