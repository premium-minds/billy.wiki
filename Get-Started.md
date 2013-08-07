# About this guide
This guide combines an overview of Billy with a quick tutorial that helps you to get started with it.

This guide covers:

 * Main Features
 * How to add Billy to your project
 * Basic Operations

# Overview
Billy is a billing library for applications providing them with ability to create, manage, store and export billing related artifacts such as invoices and credit notes. It supports the creation and exportation of persisted information in PDF and SAF-T format.

Billy was built to be easily extended in order to support additional taxing systems for different countries. Billy's core module was developed in regard to the OECD's SAF-T schema, to provide a standard point for other possible implmentations of modules for other countries.

The goal is for all legislation modules such as the core or billy-portugal module to be compliant with the existing legislation for its region. However, we do not in any way intend to provide a certified library for each country, this is should be the responsibility of applications that will use billy.

# Get Billy
You can obtain billy by downloading the latest [release](https://github.com/premium-minds/billy/releases) or by cloning the latest sources from [GitHub](https://github.com/premium-minds/Billy)

## Maven projects
Add the following maven dependency to your project:

    <dependency>
       <groupId>com.premiumminds</groupId>
       <artifactId>billy-platypus</artifactId>
       <version>0.0.1-SNAPSHOT</version>
    </dependency>

Check out [sonatype repository](https://oss.sonatype.org/index.html#nexus-search;quick~billy) for latest releases.

# Main features


# Basic Operations
Get a new instance of Billy.

  BillyPortugal billyPortugal = new BillyPortugal();

## Builders


## Services

## Emission Service
### Invoice
### Simple Invoice
## Export service
### SAF-T
### PDF