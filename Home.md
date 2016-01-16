Welcome to the poi-excel-utils wiki!

##Download
- add this following configration to your settings.xml file
```
 <profile>
     <id>allow-snapshots</id>
        <activation><activeByDefault>true</activeByDefault></activation>
     <repositories>
       <repository>
         <id>snapshots-repo</id>
         <url>https://oss.sonatype.org/content/repositories/snapshots</url>
         <releases><enabled>false</enabled></releases>
         <snapshots><enabled>true</enabled></snapshots>
       </repository>
     </repositories>
   </profile>
``` 

- add this following dependency to your pom.xml file
```
<dependency>
    <groupId>org.hellojavaer</groupId>
    <artifactId>poi-excel-utils</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</dependency>
```

##Read example
![image](https://github.com/hellojavaer/poi-excel-utils/blob/master/src/test/resources/img/read-demo-1.png)

##Write example

![image](https://github.com/hellojavaer/poi-excel-utils/blob/master/src/test/resources/img/write-demo-2.png)
