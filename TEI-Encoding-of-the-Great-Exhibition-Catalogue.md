# Table of Contents

[Coding Overview](#codeview)

[Populating the TEI Header](#teiheader)

[`<fileDesc>`](#fileDesc)

[`<encodingDexc>`](#encodingDesc)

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

The TEI header for the file `GE_17.xml` stands as an exemplus for the headers used across this project.

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="http://www.tei-c.org/release/xml/tei/custom/schema/relaxng/tei_all.rng" type="application/xml"
	schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://raw.githubusercontent.com/Gia-Alexander/HIST630/master/GESchematron.sch" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://raw.githubusercontent.com/Gia-Alexander/HIST630/master/RebuiltODD.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0">
   <teiHeader>
      <fileDesc>
         <titleStmt>
            <title>TEI Encoding of the Introduction to Class 17 from <bibl><title> Volume III of the
                     Official Catalogue of the Great Exhibition of the Works of Industry of All
                     Nations <date when="1851">1851</date>(4 vols.),</title><biblScope unit="page"
                     from="536" to="537"/></bibl></title>
         </titleStmt>
         <publicationStmt>
            <authority>Gia O. Alexander</authority>
            <pubPlace>College Station, TX</pubPlace>
            <date>Fall 2019</date>
            <availability>
               <licence>This work is licensed under a Creative Commons Attribution 4.0 International
                  Licence and may be freely reused with attribution.</licence>
               <p>The primary source material for this project is available in the public domain at
                  archive.org.</p>
            </availability>
         </publicationStmt>
         <sourceDesc>
            <p>Information about the publication of the source work. Introductions to sections of
               the catalogue containing information about about writing substrates, implements and
               accessories excerpted from <bibl><title>Volume III of the Official Catalogue of the
                     Great Exhibition of the Works of Industry of All Nations <date when="1851"
                        >1851</date></title> (4 vols.) from <publisher>Archive.org</publisher>,
                  scanned from <placeName ref="#HarvardCollege">Harvard College Library</placeName>
                  by <publisher>Google Books</publisher>. <idno type="URI">
                     https://archive.org/details/officialcatalog06unkngoog/page/n14</idno></bibl>
            </p>
         </sourceDesc>
      </fileDesc>
      <encodingDesc>
         <classDecl>
            <taxonomy>
               <category xml:id="Paper">
                  <catDesc> PAPER, PRINTING, AND BOOKBINDING </catDesc>
                  <category xml:id="BulkPaper">
                     <catDesc>A. Paper in the raw slate as it leaves the mill, such as Brown Paper,
                        Millboards, Printing, Writing, and Drawing Papen, &amp;c.</catDesc>
                  </category>
                  <category xml:id="Stationery">
                     <catDesc>B. Articles of Stationery, as Envelopes, Lace Papers, Fancy Papers,
                        Ornamented and Glazed Papers, Sealing-wai, Wafers, inks of ail kinds,
                        &amp;c.
                           <idno type="URI">https://hobancards.com/stationery-of-the-victorian-era</idno>
                     </catDesc>
                  </category>
                  <category xml:id="CardStock">
                     <catDesc>C. Pasteboards, Cards, &amp;c. ; and Scaleboard Boxes, Cartonnerie,
                        &amp;c.</catDesc>
                  </category>
                  <category xml:id="Printing">
                     <catDesc>D. Printing, not including printing as a fine art, and Printing Inks
                        and Varnishes ; Bookbinding in cloth, velvet, vellum, &amp;c. ; Fancy Books,
                        Portfolios, Desks, &amp;c,</catDesc>
                  </category>
               </category>
            </taxonomy>
         </classDecl>
      </encodingDesc>
   </teiHeader>
```
<a name="fileDesc">`<fileDesc>`

This element contains the title statement `<titleStmt>`, publication statement `<publicationStmt>`, source description `<sourceDesc>`, and licensing information for the encoded files in this project. Here, I have taken care to differentiate between the title and publication information for my present project versus that of the primary source. Using the `<bibl>` element, I carefully specify which copy of the text of the _Great Exhibition Catalogue_ I am working from. To aid potential users of my archive in their own digital humanities research, I also emphasize that the primary source is in the public domain by adding a `<p>` element to this effect and by pointing out that they may freely build upon my work under a Creative Commons license with attribution `<licence>`.

<a name="encodingDesc">`<encodingDesc>`

The encoding description `<encodingDesc>` provides the double-layered `<taxonomy>` of classes and subclasses of items in the _Great Exhibition Catalogue_. In the specific example above from `GE_17.xml` for Class 17: Paper, the subclasses noted above appear. I achieve the two layers of `<taxonomy>` by nesting a `<category>`  within a `<category>` .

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
