
On the JVM platform, the `LocalFileConverter` object can convert online data in a variety of formats to repository objects you can include in a `CiteLibrary` or serialize directory to CEX.  Version 2.1.1 supports building repositories of canonically citable texts from online sources.


## Building a Text Repository from local files


To build a `TextRepository` object from local files, you must catalog your texts in two XML files:  a text inventory documents how the work hierarchy is labelled and cited;  a citation configuration file documents how the passage hierarchy is mapped onto a specific file format.  In version 2.1.1, local files may either be XML or Markdown.  For XML documents, you must specify what values in the document correspond to citation values.  For Markdown documents, the citation values are generated automatically from the document's structure.  The

- TextInventory and CitationConfiguration files validating against v. 6.0 of the CTS schemas, and location of text editions in local file system
- a single properties file identifying TextInventory, CitationConfiguration and base directory for text editions in local file system

examples in

- `jvm/src/test/resources/xmlrepository`
- `jvm/src/test/resources/markdownrepository`