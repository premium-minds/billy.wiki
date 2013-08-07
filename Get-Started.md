# About this guide
This guide combines an overview of Billy with a quick tutorial that helps you to get started with it. This guide will focus on the billy-platypus, the Portuguese implementation of Billy.

# Overview
Billy is a billing library for applications providing them with ability to create, manage, store and export billing related artifacts such as invoices and credit notes. It supports the creation and exportation of the persisted information in PDF and SAF-T formats.

Billy was built to be easily extended in order to support additional taxing systems for different countries. Billy's core module was developed in regard to the OECD's SAF-T schema, providing a standard point from which other countries can extend to support their legislation.

The goal is for all modules to be compliant with the existing regulations. However, we do not in any way intend to provide a certified library, it should be the responsibility of applications that use billy to seek certification.

# Get Billy
You can obtain billy by downloading the latest [release](https://github.com/premium-minds/billy/releases) or by cloning the latest sources from [GitHub](https://github.com/premium-minds/Billy)

## Maven projects
Add the following maven dependency to your project `pom.xml`:

```xml
<dependency>
   <groupId>com.premiumminds</groupId>
   <artifactId>billy-platypus</artifactId>
   <version>0.0.1-SNAPSHOT</version>
</dependency>
```
Check out [sonatype repository](https://oss.sonatype.org/index.html#nexus-search;quick~billy) for latest releases.

# Get Started
Billy uses the [Java Persistency API](http://docs.oracle.com/javaee/6/tutorial/doc/bnbpz.html) and [Hibernate](http://www.hibernate.org/docs) to persist all of the billing information in a database.

## Initiating billy
Start by creating a new instance of Billy:
```java
BillyPortugal billyPortugal = new BillyPortugal();
```
This provides all the required mechanisms to easily mange your billing needs.

## Builders
In order to create a new entity in Billy you'll have to obtain an appropriate builder for the entity you wish to create.
 
### Building Simple Entites
Example of how to build a simple address entity:

```java
Builders builders = billyPortugal.builders();
PTAddress.Builder addressBuilder = builders.createAddressBuilder();
addressBuilder.setBuilding("Example Building")
              .setCity("Lisbon")
              .setNumber("1")
              .setISOCountry("PT")
              .setDetails("A big building")
              .setPostalCode("1000-100")
              .setStreetName("Example Street")
              .setRegion("Lisbon");
```
Build the new entity:
```java
PTAddress address = addressBuilder.build();
```
### Building complex entities

#### Building with persisted entities
Some entities are built given an UID(Universal identifier) of an entity, which implies that entity was previously persisted. Example of this is an invoice:

```java
PTInvoice.Builder invoiceBuilder = builders.invoices().createInvoiceBuilder();
invoiceBuilder.setBusinessUID( businessUID )
                 // additional sets..
              .setSettlementDate( new Date() );

```
`businessUID` should be the UID of the previously persisted invoice. ** ADD LINK TO SECTION **

#### Building with builders
Complex entities need builders from other entities, such as a Business entity, where its builder needs a builder for addresses.

```java
PTAddress.Builder addressBuilder = builders.createAddressBuilder();
addressBuilder.setBuilding("Example Building")
                  // aditional sets...
              .setRegion("Lisbon");

PTBusiness.Builder businessBuilder = builders.configuration().createBusinessBuilder();
businessBuilder.setAddress(addressBuilder)
                  // aditional sets...
               .setName("My Business");
```
After defining the business parameters you can construct the new entity by:
```java
PTBusiness business = businessBuilder.build();
```
This will create the new entity and will call `build()` for each builder passed as argument, in this case it will build `addressBuilder` and `businessBuilder`.

## Persist an entity
## Services

## Emission Service
### Invoice
### Simple Invoice
## Export service
### SAF-T
### PDF