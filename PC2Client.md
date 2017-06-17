# Introduction #

We develop a convenient (fluent query API, reasonable defaults) Java client for the [PC2 web services](http://www.pathwaycommons.org/pc2/) to use in other projects, such as in desktop Cytoscape apps, to quickly start exploring and querying the integrated PC BioPAX L3 database. Besides, we are not forcing anyone to use this client only; feel free to develop a simpler or more specific one.

# Use #
[auto-generated documentation](http://pathwaycommons.github.io/cpath2/6.1.0-SNAPSHOT/cpath-client/apidocs/index.html)

```
//using the Pathway Commons cPath2 web service URL (default):
CPathClient client = CPathClient.newInstance();
// then, result=client.create*Query()...result() or ...stringResult(format), etc.
```

in a Maven project, add to the pom.xml the following:

```
            <repositories>
	        <repository>
		    <id>ossrh</id>
		    <name>OSSRH Repository</name>
		    <url>https://oss.sonatype.org/content/groups/public/</url>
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
* the project's [tests](https://github.com/PathwayCommons/cpath2/blob/master/cpath-client/src/test/java/cpath/client/CPathClientTest.java) can be used as example;
  
Alternatively, one can add the cpath-client _fat_ jar with dependencies to a Java (or JPype) project: grab the latest fat-jar ([from here](http://www.biopax.org/m2repo/snapshots/pathwaycommons/cpath/cpath-client/6.1.0-SNAPSHOT/)).


# Other/Links #
  * http://www.biopax.org
  * http://www.biopax.org/paxtools
  * http://sourceforge.net/projects/biopax/