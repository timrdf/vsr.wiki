### What is first


### What we will cover

The page describes a graph clustering and layout algorithm.

### Let's get to it

```
<http://datahub.io/dataset/dbpedia>
   dcterms:isPartof <component/1>;
.
<http://datahub.io/dataset/linked-crunchbase>
   dcterms:isPartOf <component/1/dependent-leafs>;
   # The removal of component 1's delegate would always strand this dataset.
.
<http://datahub.io/dataset/ecco-tcp-linked-data>
   dcterms:isPartOf <component/1/dependent-leafs>;
.
<http://datahub.io/dataset/normesh>
   dcterms:isPartOf <component/1/6>; # Will connect to two other datasets.
.
```

### What is next