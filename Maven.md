## Latest release

MyBatis is published on Maven Central repository, so all you have to do is to add the following dependency to your pom.xml.
```xml
<dependency>
  <groupId>org.mybatis</groupId>
  <artifactId>mybatis</artifactId>
  <version>3.5.19</version>
</dependency>
```

## Snapshot

In case you are willing to test the _next_ version which may contain fixes and improvements committed after the last release, SNAPSHOT is available on the Sonatype's snapshots repository.  
Please add the following to your project's pom.xml or to a profile defined in your settings.xml.
```xml
<repository>
  <id>sonatype-oss-snapshots</id>
  <name>Sonatype OSS Snapshots Repository</name>
  <url>https://central.sonatype.com/repository/maven-snapshots/</url>
</repository>
```
If the next milestone version is ```3.6.0```, the snapshot version would be ```3.6.0-SNAPSHOT```.
