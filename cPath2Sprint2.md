# Run the Webservice #

## Release Date:  June 2, 2011 ##

## Goal ##
Have a web page like (or exactly as) http://www.pathwaycommons.org/pc/webservice.do?cmd=help - web service description with clickable examples.  (**May 2, 2011: After some discussions, we've decided in this phase to support the cbio-portal use case: take a set of one or more gene symbols and returning a network of interested.)**

The web service will consist of search, get, and graph commands.  The search command accepts free text and returns a list of relevant RDF IDs.  The get command accepts a RDF ID and returns the record in a variety of formats.  The graph command accepts one or more id's and returns a graph based on the desired query.

All commands accept various parameters which affect its behavior.  See

http://code.google.com/p/pathway-commons/wiki/cPathSquaredWebService



## Tasks ##
&lt;wiki:gadget url="http://baderlab.org/GaryBader?action=AttachFile&do=get&target=WeekNumberGoogleGadget.xml" height="50" width="800" border="0" /&gt;

|ID| NAME | DESCRIPTION | ETA | OWNER |  STATUS |  WEEK#21 | WEEK#22|
|:-|:-----|:------------|:----|:------|:--------|:---------|:-------|
| 1 | SIFNX Converter | Add ability to query interaction attributes |  | Emek | done - with inverse and union accessors |
| 2 | Graph Queries | Connect graph queries to cpath-service |  | Ozgun | done |
| 3 | Output Format | Connect GSEA, BINARY-SIF, EXTENDED BINARY-SIF (SIFNX) converters to cpath-service | 1 day | Benjamin | Complete |
| 4 |Query Utils| Add "non-atomic" instruction for traversing from xrefs to entities |  | Emek | Postponed - not needed for this sprint|
| 5 | Filtering | Add support to filter search results by data source, organism, and BioPAX class type to cpath-service, cpath-web-service (may require changes in paxtools-core) |  | Igor | done |
| 6 | Help Page (prototype)| Improve the "/help" command. Create a web page that describes the web service  | 1 week | Igor | done |
| 7 | Web Service Page | Create a web page which describes the web service and provides example URLs | 1 week | Benjamin | Complete |
| 8 | Populate database | Import UniProt, !ChEBI, Reactome (Hs) and NCI data into production database |  | Igor | re-importing | done (with errors, but usable) | re-importing all; making a full-export (for testing) and validation feedback |
| 9 | Testing | Test correctness of select web service calls e.g. graph |  | Ethan|  |
| 10 | Testing | Create public testing server (e.g. on miso) |  | Ben|  |
| 11 | Testing | Test completeness and correctness of data.  Revisit BMP signaling pathway merge |  | Emek, Ozgun & Gary |  |

## Dates ##
  * Start - TBA
  * End -  July 17, 2011

[Here is a dashboard](https://spreadsheets.google.com/spreadsheet/ccc?key=0Ag6KD6MljCkYdERKa1lkd1RZUnRGNFd3ZmtNVDNRS3c&hl=en_US), another view on the same Sprint's tasks.

Complete.
