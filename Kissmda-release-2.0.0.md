**(1)** **Extension Mechanism with Event, Event Bus and Listener:** we added extension mechanism. 
With this you can do following things:

* Define your Event.
* Publish your Event through Event Bus. Here is an example how to inject your EventBus and publish
your defined event _PrimitiveTypeCodesCreatedEvent_:

[[resources/release-2.0.0/publish-event.png]]

* Subscribe and react to the Event with Listener. Example can be found here: [TypesExtensionHandler.java](https://github.com/crowdcode-de/KissMDA/blob/master/cartridges/kissmda-extensions-examples/src/main/java/de/crowdcode/kissmda/extensions/examples/TypesExtensionHandler.java). Here is the code snippet:

[[resources/release-2.0.0/subscribe-event.png]]

**(2)** With the extension mechanism we implemented an **import statements optimizer**. 
Now the generated codes don't use fully qualified name, instead they use optimized
import statements.

[[resources/release-2.0.0/optimized-import.png]]

**(3)** Now we can configure the Cartridges and Extensions in some **order**. Remember to register the event listeners first (subscribe) before you register the publisher.

[[resources/release-2.0.0/pom-order-register.png]]

**(4)** We did some bug fixes and enhancements for KissMDA Simple Java Cartridge (see the closed issues below).

**(5)** [[All closed issues for 2.0.0|https://github.com/crowdcode-de/KissMDA/issues?milestone=4&state=closed]]