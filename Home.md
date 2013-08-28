Billy is a billing library for applications providing them with ability to create, manage,  and store billing artifacts such as invoices and credit notes. It also supports the export of the persisted data in PDF and SAF-T formats.

Billy was built to be easily extended to support additional taxing systems for different countries. 
Billy's core module was based on the OECD's SAF-T schema, providing a standard module from which one can extend and further develop to support new modules for different legislation.

The objective is for all modules to be compliant with the existing regulations for their country/region. However, we do intend to provide a certified library. This should be the responsibility of any application that uses or will use Billy.

# Get Billy
You can obtain Billy by downloading the latest [release](https://github.com/premium-minds/billy/releases) or by cloning the latest sources from [GitHub](https://github.com/premium-minds/Billy)

## Maven projects
Add the following maven dependency to your project `pom.xml`:

```xml
<dependency>
  <groupId>com.premiumminds</groupId>
  <artifactId>billy-portugal</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```
Check out [sonatype repository](https://oss.sonatype.org/index.html#nexus-search;quick~billy) for latest snapshots and releases.

***

# Get Started Guide
This guide combines an overview of Billy with a quick tutorial that helps you to get started. It will focus on the billy-portugal module, the Portuguese implementation of Billy.

## Requirements


## Configuring billy's database
Billy uses the [Java Persistency API](http://docs.oracle.com/javaee/6/tutorial/doc/bnbpz.html) and [Hibernate](http://www.hibernate.org/docs) to persist all of the billing information in a database.

## Initiating Billy
Start by creating a new instance of Billy:

```java
BillyPortugal billyPortugal = new BillyPortugal();
```

This provides your application with quick access to all main features of Billy. 

From here you can access:

1. Builders
2. Services
3. Taxes
4. Contexts
5. Customers

### Bootstrap Billy
Bootstrap incorporates entities that are essential for any application using Billy's, for instance, the billy-portugal bootstrap provides you with all the contexts and taxes required for Portuguese legislation, providing an easy and quick start for new applications using Billy.

To bootstrap your application:

** ADD HERE **

## Builders
In order to create a new entity in Billy you'll have to obtain an appropriate builder for the entity you wish to create. 

`Builders` provides you with all the available builders. You can obtain them following way:
```java
Builders builders = billyPortugal.builders();
```

Example of how to build a simple `address`:
```java
Builder<PTAddress> addressBuilder = builders.createAddressBuilder().setBuilding("Example Building")
              .setCity("Lisbon")
              .setNumber("1")
              .setISOCountry("PT")
              .setDetails("A big building")
              .setPostalCode("1000-100")
              .setStreetName("Example Street")
              .setRegion("Lisbon");
```

In some cases we need to build the new entity with with priviously peristed entities. An example is the invoice builder which receives the `UID` for a `business`. 
```java
builders.invoices().createInvoiceBuilder().setBusinessUID(businessUID)
                 // additional sets..
              .setSettlementDate(new Date());
```
`businessUID` should be the `UID` of the persisted business entity. To persist an entity, check how to persist an entity. ** ADD LINK **

Builders may receive other entities' builders. An example is the `business` entity which uses an address builder to define its `address`.
```java
builders.createAddressBuilder().setBuilding("Example Building")
                  // aditional sets...
              .setRegion("Lisbon");

builders.configuration().createBusinessBuilder().setAddress(addressBuilder)
                  // aditional sets...
               .setName("My Business");
```

## Services
`BillyPortugal` provides you with the needed services for you application.

```java
Services portugalServices = billyPortugal.services();
```

### Persistence
You can easily get all the CRUD operations available for each entity through Billy's `PersistenceServices`. 
```java
PersistenceServices persistenceServices = portugalServices.entities();
```
#### Create an Entity
To save a new `business` in the database. 
```java
persistenceServices.business().create(businessBuilder);
```
This will build the entity then persist it.

#### Update an Entity
Some entities can be updated with new information after being stored in the database.

First we must obtain the previously persisted entity by its `UID`:
```java
PTBusiness business = persistenceServices.business().get(businessUID);
```

After obtaining the entity we must rebuild it with the new desired information. 
To do this we need to create a new builder with the information of the previous entity.

```java
Builder<PTBusiness> businessBuilder = builders.configuration().createBusinessBuilder(business);

// some change                                       
businessBuilder.setName("New Business Name");
```

Finally, we use the persistence services to update the entity in the database.
```java
persistenceServices.business().update(businessBuilder);
```

### Issuing Service
To issue a new invoice you'll need its `builder` as well as all issuing parameters.

#### Invoice parameters
This encapsulates the needed parameters to issue your invoice, such as PrivateKey, PublicKey, Series, etc.

```java
PTIssuingParams invoiceParameters = PTIssuingParamsImpl();
```
To set the `PrivateKey` and `PublicKey` you can use the provided `KeyGenerator` to generate your keys.
```java
KeyGenerator gen = new KeyGenerator("private/key/dir/pkey.pem");
```

```java
invoiceParameters.setPrivateKey(gen.getPrivateKey());
invoiceParameters.setPublicKey(gen.getPublicKey());
invoiceParameters.setSeries("New Series");
```

#### Issuing the document
After defining the all the parameters you simple issue the document:
```java
portugalServices.issueDocument(invoiceBuilder, ivoiceParameters);
```
## Export service
### SAF-T
### PDF