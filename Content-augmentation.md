### What is first

* Content augmentation can be performed after [[Recovering Data from View]]
* This process is discuss in our paper [Content-preserving Graphics](https://github.com/timrdf/ieeevis/wiki/COLD-2013-Supplemental-Material).

### What we will cover

How to use the [vsr-follow.sh](https://github.com/timrdf/vsr/blob/master/bin/vsr-follow.sh) script to crawl Linked Data.

### Let's get to it

Usage:
```
$ vsr-follow.sh
usage: vsr-follow.sh [-w] [-od <directory>] <graphic-file> [--no-sameness] [--start-to] [--follow <rdf-property>+]

                      -w : write the output to file.
         -od <directory> : write the outputs into the given directory.
          <graphic-file> : GRDDL-annotated XML file.
           --no-sameness : do not follow owl:sameAs, prov:specialization, or prov:alternateOf on followed objects.
              --start-to : clear the visit list.
 --follow <rdf-property> : after dereferencing the depictions, also resolve all objects of the given RDF property.
```



### What is next

* Prizms' [pr-neighborlod](https://github.com/timrdf/prizms/wiki/pr-neighborlod) also uses vsr-follow.sh.
* Prizms' [pr-aggregate-pingback](https://github.com/tetherless-world/opendap/wiki/Use-case:-Disneyland#wiki-retrieving-verifying-and-publishing-the-prov-pingback) also uses vsr-follow.sh.