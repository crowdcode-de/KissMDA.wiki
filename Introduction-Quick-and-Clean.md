### Introduction to Application Developers: Quick and Clean in Three Minutes

* You create a Maven project based on KissMDA App Maven archetype: [kissmda-maven-app-archetype](https://github.com/crowdcode-de/KissMDA/tree/master/maven/kissmda-maven-app-archetype):

```
mvn archetype:generate 
  -DarchetypeGroupId=de.crowdcode.kissmda.maven 
  -DarchetypeArtifactId=kissmda-maven-app-archetype 
  -DarchetypeVersion=1.0.0 
  -DgroupId="com.mytest" 
  -DartifactId="mytestapp"
  -DprojectName="mytestapp"
  -DprojectDescription="This is my first project with KissMDA"
```

* Run Maven on command line or use m2eclipse plugin in your Eclipse IDE:

```
mvn clean package
```
