As an encoding module, mts-per is composed of two part

    -PERTranslatorFactory
    -Translators

#### PERTranslatorFactory

It aims to generate PER translators during encoding and decoding.

#### Translators

For each method of the TranslatorFactory, a translator must be implemented. 
Each PERXXXXTranslator (package translator) need to extend from core translator to have access to data from asn.1 file. 
Finally, each translator implements method from its parent to encode and decode according to X.691 specification.