### You are a _**Cartridge Developer**_ if...
* You have seen a lot of boiler plate codes in your application which can be optimized by generating them.
* You want to have a strict control of your application architecture (== you are the software architect of the application).
* You want to offer other [application developers](Introduction-App-Developers) the power of Model Driven Software Development so that they can model using UML2 and generate, e.g Java codes.


### What are your steps to create a cartrige for KissMDA?
* You create a Maven project based on KissMDA Cartridge Maven archetype: [kissmda-maven-cartridge-archetype](https://github.com/crowdcode-de/KissMDA/tree/master/maven/kissmda-maven-cartridge-archetype)
* You need to learn how to use [UML2 and JDT frameworks for Eclipse](Programming-with-Eclipse-UML2-and-JDT).
* You need to know what functionalities we already offer from our [kissmda-core](https://github.com/crowdcode-de/KissMDA/tree/master/core/kissmda-core) component.
* You need to design your _**UML profile**_. This is the "language" of your own. Based on this profile you will design your _**transformator **_(== the code that reads your UML model and generates some stuffs (Java class, XML files, etc.) based on your UML profile).
* Don't forget to unit test and integration test your cartridge's codes. For this purpose you need to build a UML model which uses the UML profile as if you were an [application developer](Introduction-App-Developers).
* That's it. 

### Do we have an example of a cartridge which powered by KissMDA?
* Yes, here we are: [kissmda-cartridges-simple-java](https://github.com/crowdcode-de/KissMDA/tree/master/cartridges/kissmda-cartridges-simple-java)