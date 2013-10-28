### You are a _**Cartridge-Extension Developer**_ if...

* You are a cartridge developer and at the same time you want to offer all other cartridge developers a way to 
extend your cartridge. For example you are doing a JPA cartridge and you want to offer to all other cartridge developers to extend your JPA cartridge by adding JPA provider - Hibernate, OpenJPA or EclipseLink - specific extensions.


### What are your steps to create extensions for a cartrige in KissMDA?

* KissMDA Core offers an **Event Bus** running as singleton already instantiated in the core framework ([CoreModule](https://github.com/crowdcode-de/KissMDA/blob/master/core/kissmda-core/src/main/java/de/crowdcode/kissmda/core/CoreModule.java)). 
* To be able to offer extensions you just simply add an Event to your cartridge, trigger this in the right place and publish it to the Event Bus.
* As a Cartridge Extension Developer you just need to register some handlers to the Event Bus which will be called if the corresponding events are triggered.
* Important to remember Extension is just a normal KissMDA Cartridge. You will be able to write your own cartridge and the same time:
  * offer some extensions for other cartridges (= _**Events published**_) or    
  * handles and reacts to some events which are published by other cartridges (= _**Events handled**_).
* To use them in your application in a matter of configuring the KissMDA Maven plugin:

```
...
<configuration>
                                        <!-- You have to choose between transformerScanPackageNames and transformerNameWithOrders 
                                                If you put both the transformerNameWithOrders wins -->
                                        <transformerScanPackageNames>
                                                <!-- You get all the transformers under this package name -->
                                                <transformerScanPackageName>de.crowdcode.kissmda.cartridges</transformerScanPackageName>
                                        </transformerScanPackageNames>
                                        <!-- We put both, so this transformerNameWithOrders wins -->
                                        <transformerNameWithOrders>
                                                <!-- You put the transformers with order -->
                                                <transformerNameWithOrder>
                                                        1:de.crowdcode.kissmda.cartridges.extensions.ExtensionExamplesTransformer
                                                </transformerNameWithOrder>
                                                <transformerNameWithOrder>
                                                        2:de.crowdcode.kissmda.cartridges.simplejava.SimpleJavaTransformer
                                                </transformerNameWithOrder>
                                        </transformerNameWithOrders>
                                        <modelFile>src/main/resources/model/emf/test-uml.uml</modelFile>
                                        <loggingLevel>SEVERE</loggingLevel>
                                </configuration>
...
```


### Do we have an example of extensions which powered by KissMDA?

* Yes, here we are: [kissmda-extensions-examples](https://github.com/crowdcode-de/KissMDA/tree/master/cartridges/kissmda-extensions-examples)