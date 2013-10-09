### What is first

* [Rubber, meet road](https://github.com/timrdf/vsr/wiki#rubber-meet-road)

### Let's get to it

First, get VSR's dependencies:

```
git clone git://github.com/timrdf/csv2rdf4lod-automation.git
```

Then, get the repository:

```
git clone git://github.com/timrdf/vsr.git
```

Then set your `CLASSPATH` and `PATH` environment variables to include those that VSR needs:

```
export CLASSPATH=$CLASSPATH`vsr/src/vsr-situate-classpaths.sh`
export PATH=$PATH`vsr/src/vsr-situate-paths.sh`
```

See the usage:

```
vsr2grf.sh --help
```

Grab an RDF file to render graphically using one of [many visual strategies](https://github.com/timrdf/vsr/tree/master/src/xsl/from) to one of [many target graphical formats](https://github.com/timrdf/vsr/tree/master/src/xsl/to):

```
curl -O http://dig.csail.mit.edu/2008/webdav/timbl/foaf.rdf
vsr2grf.sh rdf graffle -w foaf.rdf 
```

### What is next

* [Rubber, meet road](https://github.com/timrdf/vsr/wiki#rubber-meet-road)
* [[General Strategies for Visualizing RDF Graphs]]