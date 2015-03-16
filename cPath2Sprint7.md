# Gene Symbols Support and ID-Mapping #

## Goal ##

Make cpath2 graph query web service "understand" gene symbols in user queries and return a reasonable (best guess) sub-network (i.e., one will use official gene symbols as values for the 'source' and/or 'target' query parameters,  along with full URIs, as it's currently.  This is also one of goals stated in the Pathway Commons grant (thus - a requirement).

Although one can get much from the current system, this work will also make things easier for most users (in most cases, they would probably have to first use our powerful "/search" query, i.e., at by least using datasource/organism/type filters, and perhaps even Lucene syntax, to find good top hits to be used as sources or targets in following "/graph" or "/get" queries...)

Currently, users can either guess URIs (prone to errors, risks, incomplete data coverage) or - combine of two "atomic" cpath2 web services (flexible but does not **get the most out of the BioPAX data in hands and beyond**): a) a full-text search by gene names, source, organism, biopax type (very powerful and confusing; also original pathway data do not 100% guarantee one finds a protein/gene by name); then b) analyze the search results to extract relevant URIs from (all or some of) search hits to run a graph query.  So, currently, our users utilize more freedom which comes with more responsibility (whereas we have less of it) for their results. Adding this new feature means doing more analysis, data post-processing, taking responsibility by our team (for introducing new/inferred relationships), but most of users should be satisfied and find it very convenient and useful. This includes and requires several decisions to be made regarding to what kind of id-mapping technology/tables to use and to what extend (hopefully, quite minimalistic and very specific) and pathway data post-processing (e.g., infer and auto-generate more xrefs based on existing BioPAX data).

We hope this Sprint can aslo improve merging of data (due to in-parallel improving and updating the biopax-validator, normalizer, and also that the id-mapping and newly generated xrefs will increase chances for a not-so-well-defined original protein/chemical reference to match/merge with canonical uniprot/chebi one, and for a ws query to hit a previously missed molecules or a sub-network of interest in our database)


## Tasks ##

[TODO Summary](http://code.google.com/p/pathway-commons/issues/list?can=1&q=sprint=Sprint-7&sort=id&colspec=ID%20Type%20Product%20Sprint%20Milestone%20Status%20Priority%20Owner%20Summary)

  * [issue 150](https://code.google.com/p/pathway-commons/issues/detail?id=150)
  * [issue 151](https://code.google.com/p/pathway-commons/issues/detail?id=151)
  * [issue 152](https://code.google.com/p/pathway-commons/issues/detail?id=152)
  * Test and Review

## Dates ##
  * Start - December 2012
  * End -  January-February, 2013
