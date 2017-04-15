>(For complete information on how to create a `CiteLibrary` programmatically, see the API documentation.)


The simplest way to create a `CiteLibrary` is from a String of data in CITE Exchange format (CEX).  To quote the  CEX specification,

> The CITE Exchange format is a plain-text, line-oriented data format for serializing citable content following the models of the CITE Architecture. Distinct types of content are grouped in separate labelled blocks ... so that a single CEX source can integrate any content citable in the CITE Architecture.



**TBA**

- use a CEX source.  See [CEX specification](https://github.com/cite-architecture/citedx/blob/master/docs/CEX.md)
- works in JS or JVM
- must include `#!citelibrary` block
- to include a TextRepository in the Library, must include *both* a `#!ctscatalog` and a `#ctsdata` block.
- link to example CEX files in `jvm/src/test/resources`

Code examples:

If `cex` is a string of data in CEF format, then 

    val citeLibrary = CiteLibrary(cex)

JVM ONLY: if `cexfile` is a file with data in CEX format, then


    val val citeLibrary = CiteLibrarySource.fromFile(cexfile)

