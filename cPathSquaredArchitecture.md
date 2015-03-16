# Goal #

Reengineer [cPath](http://cpath1.pathway-commons.googlecode.com/hg/) software (actually, its derivative that drives the pathwaycommons.org instance) to support BioPAX Level 3 and beyond, advanced graph-theoretic queries and other enhancements, such as incremental updates of pathway data.

To see the phases that describe the development process and where we are in the process.

# Architecture #

cPath2 will be built on a Paxtools/Hibernate core and use Spring Framework (Core IOC, MVC, AOP, etc.).  In addition, Maven2 will be used to manage software library dependencies, builds and releases.
cPath2 will be comprised of the following sub-projects or modules:
  * accessing a persisted biopax model using the Paxtools API
  * persisting and retrieving various types of data and metadata into the warehouse
  * pre-merge pipeline: fetching, converting, cleaning, normalizing (also miriam access and id-mapping), validating, merging of pathway data
  * merger: for saving the pre-processed pathway, molecules (warehouse) and ontology data into the main PC database (global model)
  * admin console, which allows various processes to be kicked off via cron, such as fetching or merging of data
  * web service (more detailed information is found on the [cPathSquaredWebService](cPathSquaredWebService) page)
  * command line service (shell, scripting service)

# Source Code #
http://code.google.com/p/pathway-commons/source/

# Migration #

We suggest that for some period of time there will exist two Pathway Commons web resources, the old (BioPAX L2, cPath) and new (BioPAX L3, cPath2), at the same time, but only the latter will be actively developed and data there updated. Eventually, the former will become obsolete (when exactly depends on users's feedback and vote).

## New PC2 (cPath2 based) ##

  * [Design](http://code.google.com/p/pathway-commons/wiki/cPathSquaredWebService)
  * [Web Service Description](http://www.pathwaycommons.org/pc2/)
  * [some tests (code)](http://code.google.com/p/pathway-commons/source/browse/cpath-web-service/src/test/java/CPathWebserviceTest.java)
  * [tests using cpath-client (code)](http://code.google.com/p/pathway-commons/source/browse/cpath-client/src/test/java/cpath/client/CPathClientTest.java)
  * [PC Home](http://www.pathwaycommons.org)

## Old PC (cPath1 based) ##

  * [Web Portal](http://www.pathwaycommons.org/pc/)
  * [Web Service Description](http://www.pathwaycommons.org/pc/webservice.do?cmd=help)
