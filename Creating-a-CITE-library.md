>(For complete information on how to create a `CiteLibrary` programmatically, see the API documentation.)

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

