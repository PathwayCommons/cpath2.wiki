# Introduction #

We develop a convenient Java client (cPath2 client) for the [new PC web services](http://www.pathwaycommons.org/pc2/) to use in other projects, such as in Cytoscape apps, to quickly start exploring and querying the integrated PC BioPAX L3 database. Besides, we are forcing anyone to use this client only; feel free to develop a simpler and or more specific one.

# Goals #

To develop a swiss-army-knife Java client for the cPath2 web services (BioPAX Level 3). To make it  provide a convenient fluent query API, reasonable defaults, and documentation.

# Details #

## Backlog ##
| **Requirements**  | **Priority**  | **Size/Complexity**  |
|:------------------|:--------------|:---------------------|
|  Basic programmatic access to all cPath2 atomic commands and parameters (without processing the results, not adding layers of data interpretation) |  medium | small/normal  |
|  Advanced access/analysis on top of cPath2 (post-process results; built-in complex queries (series of server calls); FAQ use-cases queries, e.g., search that includes guessing, id-mapping, data inference/merging, etc.) | medium | large/complex  |
|  Easy get to (PC) BioPAX L3 data using Paxtools library (for tests/examples/docs) |  high | medium/moderate |
|  Accessing cPath2 resources from the new Cytoscape plugin/app |  high | medium/complex  |


**Note:** the latest, stateless client class, is **_CPathClient_**, whereas _CPath2Client_ is the deprecated one (stateful, had problems with HTTP redirects).

## Usage ##
[auto-generated documentation](http://pathwaycommons.github.io/6.1.0-SNAPSHOT/cpath2/cpath-client/index.html)

```
//using the Pathway Commons cPath2 web service URL (default):
CPathClient client = CPathClient.newInstance();
// then, result=client.create*Query()...result() or ...stringResult(format), etc.
```

in a Maven project, add to the pom.xml the following:

```
            <repositories>
                <repository>
                        <id>biopax.releases</id>
                        <name>BioPAX Repository</name>
                        <url>http://www.biopax.org/m2repo/releases/</url>
                        <snapshots>
                                <enabled>false</enabled>
                        </snapshots>
                </repository>
                <repository>
                        <id>biopax.snapshots</id>
                        <name>BioPAX Snapshots Repository</name>
                        <url>http://www.biopax.org/m2repo/snapshots/</url>
                        <snapshots>
                                <enabled>false</enabled>
                        </snapshots>
                </repository>
            </repositories>
            <dependencies>
                <dependency>
                        <groupId>pathwaycommons.cpath</groupId>
                        <artifactId>cpath-client</artifactId>
                        <version>6.1.0-SNAPSHOT</version>
                </dependency>
                <dependency>
                        <groupId>org.biopax.paxtools</groupId>
                        <artifactId>paxtools-core</artifactId>
                        <version>4.3.1-SNAPSHOT</version>
                </dependency>
            </dependencies>
```

See also:
  * [example pom.xml](http://github.com/PathwayCommons/CyPath2/blob/develop/pom.xml) (please ignore OSGi and Cytoscape specifics if you are not making a Cytoscape 3 app);
  * see also how to use, e.g., client.create\* methods [here](http://github.com/PathwayCommons/CyPath2/blob/develop/src/main/java/org/pathwaycommons/cypath2/internal/CyPC.java);
  * this project's [tests](https://github.com/PathwayCommons/cpath2/blob/master/cpath-client/src/test/java/cpath/client/CPathClientTest.java) can be used as example too.

Alternatively, simply add the cpath-client _fat_ jar with dependencies to your Java (or JPype) project: grab the latest fat-jar ([from here](http://www.biopax.org/m2repo/snapshots/pathwaycommons/cpath/cpath-client/6.1.0-SNAPSHOT/)).


# Other/Links #
  * http://www.biopax.org
  * http://www.biopax.org/paxtools
  * http://sourceforge.net/projects/biopax/
