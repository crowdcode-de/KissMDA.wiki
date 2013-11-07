### You are an _**Application Developer**_ if...
* You develop your Java application and want to use the power of Model Driven Software Development with UML2.
* You are using the KissMDA cartridges available which are build by one or many [cartrige developers](Introduction-Cartridge-Developers).


### What are your steps to create an application powered by KissMDA?
* You create a Maven project based on KissMDA App Maven archetype: [kissmda-maven-app-archetype](https://github.com/crowdcode-de/KissMDA/tree/master/maven/kissmda-maven-app-archetype).
* You configure the [KissMDA Maven plugin](https://github.com/crowdcode-de/KissMDA/tree/master/maven/kissmda-maven-plugin) to use one or many of the available cartridges.
* You model your application with your chosen UML2 tool, like MagicDraw or just [plain Eclipse](http://wiki.eclipse.org/MDT/UML2/Getting_Started_with_UML2).
* You generate with Maven some of generated sources under target/generated-sources and extend all the codes with your own codes.
* That's it. 
* Don't forget to unit test and integration test your codes.
* Important to remember: 
  * Your _**UML model is your source code**_, so handle it with care!
  * Your _**UML model is the first class citizen in your project**_, so use execellent tools to work with them!
  * Never commit generated codes and files into your versioning system! _**Only commit the real source codes!**_


### Do we have an example of an application which powered by KissMDA?
* Yes, here we are: [kissmda-app-test](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test). This app uses following cartridge: [kissmda-cartridges-simple-java](https://github.com/crowdcode-de/KissMDA/tree/master/cartridges/kissmda-cartridges-simple-java)

### Simple Application "kissmda-app-test" using "kissmda-cartridges-simple-java"
The simple application "kissmda-app-test" consists of just Entity, Service and Exception classes:

[[https://raw.github.com/crowdcode-de/KissMDA/master/app-examples/kissmda-app-test/src/main/docs/testapp-classdiagram.jpg]]

From these classes we just want to generate the Java interfaces. What should we do? Let's take a fast look at our _**Seven Steps to Heaven**_!

#### (1) We need a Maven project
Yes, this is the first step we need to make and here is an example Maven project: [kissmda-app-test](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test). To create a new Maven app project we can use the Maven archetype: [kissmda-maven-app-archetype](https://github.com/crowdcode-de/KissMDA/tree/master/maven/kissmda-maven-app-archetype).

#### (2) We need one or more KissMDA cartridges to generate artifacts from the UML model
We choose to use the cartridge [kissmda-cartridges-simple-java](https://github.com/crowdcode-de/KissMDA/tree/master/cartridges/kissmda-cartridges-simple-java), which just generates the Java interfaces out of the Entity classes. 
* In our pom.xml we need to add **kissmda-maven-plugin** which takes the UML model and use the given cartridge and generate the source codes. Here is the [pom.xml](https://github.com/crowdcode-de/KissMDA/blob/master/app-examples/kissmda-app-test/pom.xml).
* We also need the **build-helper-maven-plugin** which takes the target directory (target/generated-sources/java) and add it into the compiler source directory, so that we can compile the generated classes.

#### (3) We need an UML model
As we see above, the class diagram is just very simple.
* We use MagicDraw to create our UML model. Here is the location of the model file: [test-uml.mdzip](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test/src/main/resources/model)
* We need to export the MagicDraw model into EMF UML2 file in this directory: [emf](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test/src/main/resources/model/emf). This is the file which will be read by the cartridge: [test-uml.uml](https://github.com/crowdcode-de/KissMDA/blob/master/app-examples/kissmda-app-test/src/main/resources/model/emf/test-uml.uml)
* We need to know how to mark our model with Stereotypes and Tagged Values. In our example just take a look at this file: [Readme of kissmda-cartridges-simple-java](https://github.com/crowdcode-de/KissMDA/blob/master/cartridges/kissmda-cartridges-simple-java/README.md).

#### (4) We need try to generate from the UML model to our first Java interfaces
* Just use **mvn generate-sources** to generate the codes.
* Don't forget this: **never ever** put the generated files into the versioning system (Git, SVN)!
* In Maven we have "target" directory. Our generated Java source codes can be found in this standard Maven directory: **target/generated-sources/java**.
* We also generate all the UML documentation to each class, property and method as **Javadoc** elements. For the sake of clarity we don't show the Javadocs in the files generated below.
* Here is our generated Java Interface code for the **Person Entity**:

```
    package de.crowdcode.kissmda.testapp;
    public interface Person {
      Integer calculateAge();
      Boolean isInRetirement();
      java.util.Date[] run(byte[] content);
      void changeLastAddress(de.crowdcode.kissmda.testapp.Address address,  Boolean isLastOne);
      java.util.Collection<de.crowdcode.kissmda.testapp.components.Company> calculateOldCompanies();
      String getName();
      void setName(String name);
      java.util.Collection<de.crowdcode.kissmda.testapp.Address> getAddresses();
      void addAddress(de.crowdcode.kissmda.testapp.Address address);
      de.crowdcode.kissmda.testapp.components.Company getCompany();
      void setCompany(de.crowdcode.kissmda.testapp.components.Company company);
      java.util.Set<de.crowdcode.kissmda.testapp.Address> getNewAddresses();
      void addNewAddress(de.crowdcode.kissmda.testapp.Address newAddress);
      String getNickname();
      java.util.Collection<de.crowdcode.kissmda.testapp.components.Company> getHiddenCompanies();
      java.util.Collection<de.crowdcode.kissmda.testapp.components.Company> getOldCompanies();
    }
```

* Here is our generated Java Interface code for the **Address Entity**:

```
    package de.crowdcode.kissmda.testapp;
    public interface Address {
      de.crowdcode.kissmda.testapp.Address getOldAddress();
      java.util.Collection getOldAddresses();
      java.util.Collection<String> getNewAddresses();
      String getStreet();
      void setStreet(String street);
      de.crowdcode.kissmda.testapp.Person getPerson();
      void setPerson(de.crowdcode.kissmda.testapp.Person person);
      de.crowdcode.kissmda.testapp.AddressType getAddressType();
      void setAddressType(de.crowdcode.kissmda.testapp.AddressType addressType);
      java.util.SortedSet<de.crowdcode.kissmda.testapp.Person> getNewPersons();
      void addNewPerson(de.crowdcode.kissmda.testapp.Person newPerson);
      boolean isOld();
      void setOld(boolean old);
      de.crowdcode.kissmda.testapp.AddressSimpleType getAddressSimpleType();
      void setAddressSimpleType(de.crowdcode.kissmda.testapp.AddressSimpleType addressSimpleType);      
    }
```

* Here is our generated Java Enumeration for the **AddressSimpleType Enumeration**:

```
    package de.crowdcode.kissmda.testapp;
    public enum AddressSimpleType {
      HOME, OFFICE, UNDEFINED
    }
```

* Here is our generated Java Enumeration for the **AddressType Enumeration**:

```
    package de.crowdcode.kissmda.testapp;
    public enum AddressType {
      HOME(1), OFFICE(2);
      Integer type;
      private AddressType(Integer type) {
        this.type = type;
      }
      public Integer getType() {
        return type;
      }
    }
```

* Here is our generated Java Interface code for the **AddressService Service**:

```
    package de.crowdcode.kissmda.testapp;
    public interface AddressService {
      void createAddressFromPerson(de.crowdcode.kissmda.testapp.Address address,
        de.crowdcode.kissmda.testapp.Person person) throws 
          de.crowdcode.kissmda.testapp.exceptions.CreateAddressException, 
          de.crowdcode.kissmda.testapp.exceptions.CreatePersonException;
    }
```

* Here is our generated Java Interface code for the **PrivateAddressService Service**:

```
    package de.crowdcode.kissmda.testapp;
    public interface PrivateAddressService extends de.crowdcode.kissmda.testapp.AddressService {
      void createPrivateAddressFromPerson(de.crowdcode.kissmda.testapp.Address privateAddress,
        de.crowdcode.kissmda.testapp.Person person);
      de.crowdcode.kissmda.testapp.components.Company getPrivateCompanyByPerson(
        de.crowdcode.kissmda.testapp.Person person, 
        de.crowdcode.kissmda.testapp.PrivateCompany privateCompany) throws
          de.crowdcode.kissmda.testapp.exceptions.FinderException;
    }

```

* Here is our generated Java Interface code for the **Company Entity**:

```
    package de.crowdcode.kissmda.testapp.components;
    public interface Company {
      <T> void defineCompany(java.util.Collection<T> owners, T owner);
      java.util.Collection<de.crowdcode.kissmda.testapp.components.Company>
        calculateCompanies(java.util.Collection<de.crowdcode.kissmda.testapp.components.Company> companies,
        java.util.Collection<de.crowdcode.kissmda.testapp.Person> persons);
      String getName();
      void setName(String name);
      double getValue();
      void setValue(double value);
      java.util.Date getCreated();
      void setCreated(java.util.Date created);
      de.crowdcode.kissmda.testapp.CompanyAttribute<String, Integer> getCompanyAttribute();
      void setCompanyAttribute(de.crowdcode.kissmda.testapp.CompanyAttribute<String, Integer>   
        companyAttribute);
      de.crowdcode.kissmda.testapp.Person getVirtualPerson();
      java.util.Collection<de.crowdcode.kissmda.testapp.Person> getOldPersons();
      void setOldPersons(java.util.Collection<de.crowdcode.kissmda.testapp.Person> oldPersons);
      de.crowdcode.kissmda.testapp.HeadquarterOffice getHeadquarterOffice();
      void setHeadquarterOffice(de.crowdcode.kissmda.testapp.HeadquarterOffice headquarterOffice);
    }
```

* Here is our generated Java Interface code for the **PrivateCompany Entity**:

```
    package de.crowdcode.kissmda.testapp;
    public interface PrivateCompany extends de.crowdcode.kissmda.testapp.components.Company {
      Integer calculateRevenue();
      String getOwner();
      void setOwner(String owner);
    }
```

* Here is our generated Java Interface code for the **HeadquarterOffice Entity**:

```
    package de.crowdcode.kissmda.testapp;
    public interface HeadquarterOffice {
      java.util.Collection<de.crowdcode.kissmda.testapp.components.Company> getCompanies();
      void addCompany(de.crowdcode.kissmda.testapp.components.Company company);
      String getName();
      void setName(String name);
    }
```


* Here is our generated Java Interface code for the **CompanyAttribute Entity**:

```
    package de.crowdcode.kissmda.testapp.components;
    public interface CompanyAttribute<T, E> {
      void add(T element1, E element2);
      String getName();
      void setName(String name);
    }
```

* Here are our generated Exception Classes code for **CreateException, CreateAddressException, CreatePersonException and FinderException**:

```
    package de.crowdcode.kissmda.testapp.exceptions;
    public class CreateException extends Exception {
      private static final long serialVersionUID = 1L;
      public CreateException() {
      }
      public CreateException(Throwable cause) {
        super(cause);
      }
      public CreateException(String message) {
        super(message);
      }
      public CreateException(String message, Throwable cause) {
        super(message, cause);
      }
    }

```
```
    package de.crowdcode.kissmda.testapp.exceptions;
    public class CreateAddressException extends de.crowdcode.kissmda.testapp.exceptions.CreateException {
      private static final long serialVersionUID = 1L;
      public CreateAddressException() {
      }
      public CreateAddressException(Throwable cause) {
        super(cause);
      }
      public CreateAddressException(String message) {
        super(message);
      }
      public CreateAddressException(String message, Throwable cause) {
        super(message, cause);
      }
    }
```
```
    package de.crowdcode.kissmda.testapp.exceptions;
    public class CreatePersonException extends de.crowdcode.kissmda.testapp.exceptions.CreateException {
      private static final long serialVersionUID = 1L;
      public CreatePersonException() {
      }
      public CreatePersonException(Throwable cause) {
        super(cause);
      }
      public CreatePersonException(String message) {
        super(message);
      }
      public CreatePersonException(String message, Throwable cause) {
        super(message, cause);
      }
    }
```
```
    package de.crowdcode.kissmda.testapp.exceptions;
    public class FinderException extends RuntimeException {
      private static final long serialVersionUID = 1L;
      public FinderException() {
      }
      public FinderException(Throwable cause) {
        super(cause);
      }
      public FinderException(String message) {
        super(message);
      }
      public FinderException(String message, Throwable cause) {
        super(message, cause);
      }
    }
```



#### (5) We need to write the first Java implementations of the interfaces
* Write the Java classes which implement the generated interfaces, just like [this](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test/src/main/java/de/crowdcode/kissmda/examples/apptest).

#### (6) We should write the JUnit test classes 
* Don't forget to write the test, just like [this](https://github.com/crowdcode-de/KissMDA/tree/master/app-examples/kissmda-app-test/src/test/java/de/crowdcode/kissmda/examples/apptest)

#### (7) Enjoy your coffee and the nice documentation which is always up-to-date!
Yes, **this is the reality:** you always have up-to-date documentation on a very high level. This means you will have a very good overview about your application at any time!