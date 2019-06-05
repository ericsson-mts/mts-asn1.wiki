# Abstract

**mts-asn1** is an **Ericsson** project to support protocols write in [ASN.1](https://en.wikipedia.org/wiki/Abstract_Syntax_Notation_One) and encode in U-PER for [**mts**](https://github.com/ericsson-mts/mts). 

# Structure
![mts-asn1 structure](https://raw.githubusercontent.com/wiki/ericsson-mts/mts-asn1/Structure.jpg)
In order to parse protocol grammar file (.asn), it uses [ANTLR](https://www.antlr.org/) to generate a tree model of the grammar file. Once it's done, mts-asn1 generates translators based on the tree model which will encode and decode messages.

Binary is decoded following ASN.1 encoding rules into a dataformat. There is actually 1 ASN.1 encoding rules (U-PER) and 2 dataformats (JSON and XML).

# See also

* [User guide](https://github.com/ericsson-mts/mts-asn1/wiki/User-guide)  
* [Developpment guide]()  
* [Usefull links]()