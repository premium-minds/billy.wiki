# About this guide
This guide combines an overview of Billy with a quick tutorial that helps you to get started with it. This guide will focus on the billy-platypus, the Portuguese implementation for Billy.

# Overview
Billy is a billing library for applications providing them with ability to create, manage, store and export billing related artifacts such as invoices and credit notes. It supports the creation and exportation of the persisted information in PDF and SAF-T formats.

Billy was built to be easily extended in order to support additional taxing systems for different countries. Billy's core module was developed in regard to the OECD's SAF-T schema, providing a standard point for other possible implementations for other countries' legislations.

The goal is for all modules such as the billy-core or billy-platypus module to be compliant with the existing regulations for its region. However, we do not in any way intend to provide a certified library for each country, this is should be the responsibility of applications that will use billy.

# Get Billy
You can obtain billy by downloading the latest [release](https://github.com/premium-minds/billy/releases) or by cloning the latest sources from [GitHub](https://github.com/premium-minds/Billy)

## Maven projects
Add the following maven dependency to your project `pom.xml`:

    <dependency>
       <groupId>com.premiumminds</groupId>
       <artifactId>billy-platypus</artifactId>
       <version>0.0.1-SNAPSHOT</version>
    </dependency>

Check out [sonatype repository](https://oss.sonatype.org/index.html#nexus-search;quick~billy) for latest releases.

# Get Started
Billy uses the [Java Persistency API](http://docs.oracle.com/javaee/6/tutorial/doc/bnbpz.html) and [Hibernate](http://www.hibernate.org/docs) to persist all of the billing information in a database.

## Initiating billy
First you'll need to set up the database properties for billy. ** UPDATE THIS **

    BillyPortugal billyPortugal = new BillyPortugal();

## Builders
To create a new entity in Billy you'll have to an appropriate builder for the entity you wish to create.`Builders` provides you with all the necessary methods to create new builders.

### Building Simple Entites
Example of how to build a simple address entity:

    Builders builders = billyPortugal.builders();

    PTAddress.Builder addressBuilder = builders.createAddressBuilder();
    addressBuilder.setBuilding(building)
                  .setCity(city)
                  .setNumber(number)
                  .setISOCountry(countryISO)
                  .setDetails(details)
                  .setPostalCode(postalCode)
                  .setStreetName(street)
                  .setRegion(region);

To build the new entity:

     PTAddress address = addressBuilder.build();

## Services

## Emission Service
### Invoice
### Simple Invoice
## Export service
### SAF-T
### PDF