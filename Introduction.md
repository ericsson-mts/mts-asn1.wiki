# Historic

**mts-asn1** is an **Ericsson** project to support protocols write in [ASN.1](https://en.wikipedia.org/wiki/Abstract_Syntax_Notation_One) and encode in U-PER for [**mts**](https://github.com/ericsson-mts/mts). 

# Structure



In order to parse protocol grammar file (.asn), it uses [ANTLR](https://www.antlr.org/) to generate a tree model of the grammar file. Once it's done, mts-asn1 generate translators based on the tree model which will encode and decode messages.

