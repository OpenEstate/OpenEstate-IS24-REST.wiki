Integration with Maven
======================

The following page describes how to integrate *OpenEstate-IS24-REST* into your [Maven](https://maven.apache.org/) project.


Register the repository
-----------------------

Every **stable release** of *OpenEstate-IS24-REST* is published at the [Maven Central Repository](https://search.maven.org/#search|ga|1|org.openestate.is24). Therefore you don't need to configure any repositories in your Maven settings.

In order to get latest **development snapshots** of *OpenEstate-IS24-REST*, you need to register the [Sonatype repository](https://oss.sonatype.org/content/repositories/snapshots/org/openestate/is24/) in your `settings.xml` / `pom.xml`:

```xml
<repositories>
  <repository>
    <id>ossrh</id>
    <name>Open Source Project Repository Hosting</name>
    <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    <snapshots>
      <enabled>true</enabled>
      <checksumPolicy>fail</checksumPolicy>
    </snapshots>
  </repository>
</repositories>
```


Add dependencies
----------------

Add the following dependency to your project's `pom.xml` at minimum:

```xml
<dependency>
  <groupId>org.openestate.is24</groupId>
  <artifactId>OpenEstate-IS24-REST-Core</artifactId>
  <version>0.6-SNAPSHOT</version>
</dependency>
```

In order to use [Apache HttpClient 4.5](https://hc.apache.org/httpcomponents-client-4.5.x/) for HTTP communication, you also need the following dependency in your project's `pom.xml`:

```xml
<dependency>
  <groupId>org.openestate.is24</groupId>
  <artifactId>OpenEstate-IS24-REST-HC4</artifactId>
  <version>0.6-SNAPSHOT</version>
</dependency>
```


Happy coding
------------

From now on you can use *OpenEstate-IS24-REST* within your application. Have a look at the [[usage page|Usage-in-General]] for some example code.
