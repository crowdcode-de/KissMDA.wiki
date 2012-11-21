We use following tools for the development of KissMDA.

## Discussion Forum and Mailinglist
* [KissMDA Google Groups](https://groups.google.com/forum/#!forum/kissmda)

## Community
* [KissMDA Google+](https://plus.google.com/u/0/b/118347092823913152560/118347092823913152560/posts)

## Development Tool
* Eclipse: if you want to develop KissMDA you'll need Eclipse 3.7.x with m2e plugin. You also need some of the m2e connectors like _build-helper-maven-plugin m2e connector_. 
* For formatting the code please use _Eclipse [built-in]_ formatter and standard Eclipse style.
* To be able to open the UML model easily you need to install the UML2 Extender SDK, see this [UML2 with Eclipse introduction](http://wiki.eclipse.org/MDT/UML2/Getting_Started_with_UML2).
* Or you use one of the best UML tool available on the market [MagicDraw](http://www.nomagic.com/products/magicdraw.html). **Remember:** **UML is your code**, so it is very important! You are using Eclipse to work with your Java code, one of the best editor you can get to work with Java. So please don't save on the wrong area, you also need **the best editor for your UML!**

## Continuous Integration
* [Continuous Integration with CloudBees Jenkins](https://buildhive.cloudbees.com/job/crowdcode-de/job/KissMDA/): we use BuildHive from CloudBees to build the code on Jenkins, very cool!     
Our current build status at BuildHive CloudBees: [![Build Status](https://buildhive.cloudbees.com/job/crowdcode-de/job/KissMDA/badge/icon)](https://buildhive.cloudbees.com/job/crowdcode-de/job/KissMDA/)

## Maven Repository
* We deploy our Maven artifacts into following repositories:
  * [Sonatype OSS Maven Repository](https://oss.sonatype.org) for Snapshots and Releases
  * All release artifacts will also be synchronized to [Maven Central Repository](http://search.maven.org/)

## Maven KissMDA Parent Projects
* This KissMDA projects depend on the [kissmda-parent](https://github.com/crowdcode-de/KissMDA/tree/master/kissmda-parent) project.