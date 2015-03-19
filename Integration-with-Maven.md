Integration with Maven
======================

The following page describes how to integrate *OpenEstate-IS24-REST* into your
[Maven](http://maven.apache.org/) project.


Register the repository
-----------------------

Register the following repository to get **releases** of *OpenEstate-IS24-REST*:

```xml
<repositories>
  <repository>
    <id>OpenEstate.org</id>
    <name>OpenEstate.org</name>
    <url>http://maven.openestate.org/</url>
    <releases>
      <enabled>true</enabled>
      <checksumPolicy>fail</checksumPolicy>
    </releases>
  </repository>
</repositories>
```

Register the following repository to get **snapshots** of *OpenEstate-IS24-REST*:

```xml
<repositories>
  <repository>
    <id>OpenEstate.org</id>
    <name>OpenEstate.org</name>
    <url>http://maven.openestate.org/</url>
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
  <artifactId>OpenEstate-IS24-REST</artifactId>
  <version>0.3-SNAPSHOT</version>
</dependency>
```

In order to use [Apache HttpComponents 4.2](http://hc.apache.org/httpcomponents-client-4.2.x/)
for HTTP communication, you also need the following dependency in your project's
`pom.xml`:

```xml
<dependency>
  <groupId>org.openestate.is24</groupId>
  <artifactId>OpenEstate-IS24-REST-hc42</artifactId>
  <version>0.3-SNAPSHOT</version>
</dependency>
```

In order to use [Apache HttpComponents 4.3](http://hc.apache.org/httpcomponents-client-4.3.x/)
for HTTP communication, you also need the following dependency in your project's
`pom.xml`:

```xml
<dependency>
  <groupId>org.openestate.is24</groupId>
  <artifactId>OpenEstate-IS24-REST-hc43</artifactId>
  <version>0.3-SNAPSHOT</version>
</dependency>
```


Happy coding
------------

From now on you can use *OpenEstate-IS24-REST* within your application. Have a
look at the [[usage page|Usage-in-General]] for some example code.
