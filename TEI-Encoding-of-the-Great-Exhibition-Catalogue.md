# Table of Contents

[Coding Overview](#codeview)

[Populating the TEI Header](#teiheader)

[`<fileDesc>`](#fileDesc)

[Coding the Five Introductions](#codeintros)

[Coding the Offset Markup File](#offset)

[Coding the ODD File](#makeodd)

[Coding and Testing the Schematron File](#makeschematron)

[Generating and Associating the Schema](#makerelaxng)

[Discussion](#discussion)

[Future Work](#future)


# <a name="codeview"></a>Coding Overview

Each file in the present project is coded in XML with a TEI root element. The encoded files in this project include the following:

* GE_17.xml: Introduction to Class 17 of the _Great Exhibition Catalogue_, Paper

* GE_23.xml: Introduction to Class 23 of the _Great Exhibition Catalogue_, Metal

* GE_24.xml: Introduction to Class 24 of the _Great Exhibition Catalogue_, Glass

* GE_26.xml: Introduction to Class 26 of the _Great Exhibition Catalogue_, Furniture

* GE_29.xml: Introduction to Class 29 of the _Great Exhibition Catalogue_, Small Wares

* GEOffset.xml: Offset markup for this project for persons `<persName>` and places `placeName`

* RebuiltODD.odd: TEI customization file for this project

* GE_Schematron.sch: Schematron rules for class and subclass taxonomies

* RebuiltODD.rng: Project schema

Most of the TEI header is the same across all project files; however, each of the five primary content files contains an additional layer of taxonomy for subclasses as specified in the _Great Exhibition Catalobue_. For example, the file for Class 17, Paper, contains subclass object types for bulk paper `"BulkPaper"`, stationery `"Stationery"`, cardstock `"CardStock"`, and objects related to printing `"Printing"`. Schematron rules restrict the categorization of future `<objectName>` types to those specified in each subclass taxonomy.

# <a name="teiheader"></a>Populating the TEI Header

<a name="fileDesc">`<fileDesc>`

# <a name="codeintros"></a>Coding the Five Introductions

text

# <a name="offset"></a>Coding the Offset Markup for Persons and Places

text

# <a name="makeodd"></a>Coding the ODD File

text

# <a name="makeschematron"></a>Coding and Testing the Schematron File

test

# <a name="makerelaxng"></a>Generating and Associating the Schema

text

# <a name="discussion"></a>Discussion

text

# <a name="future"></a>Future Work

Future work entails encoding an entry for each writing-related object exhibited.
