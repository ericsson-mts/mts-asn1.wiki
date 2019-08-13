
![mts-asn1 structure](https://raw.githubusercontent.com/wiki/ericsson-mts/mts-asn1/Structure.jpg)
In order to parse protocol grammar file (.asn), it uses [ANTLR](https://www.antlr.org/) to generate a tree model of the grammar file. Once it's done, mts-asn1 generates translators based on the tree model which will encode and decode messages. 

There are two levels in a translator definition
* *Parser* side which is created by **mts-core** aim to parse ASN.1 protocol file and extract informations in order to encode and decode data later.
* *Encoder* side which is initialized with informations from below and is created by encoding modules (**mts-per**)

Binary is decoded following ASN.1 encoding rules into a dataformat. There is actually 1 ASN.1 encoding rules (PER) and 2 dataformats (JSON and XML).

**mts-asn1** is split in multiple sub-modules :

#### Core modules

mts-antlr : Generate ANTLR source file for mts-core and mts-asn1-plugin

[mts-core](https://github.com/ericsson-mts/mts-asn1/wiki/mts-core) : Parse grammar and give tools to other modules

mts-asn1-plugin : Generate java classes to help using dataformat

#### Encoding modules

[mts-per](https://github.com/ericsson-mts/mts-asn1/wiki/mts-per) : PER encoding/decoding

#### Dataformats modules 

mts-json : JSON dataformat

mts-xml : XML dataformat

