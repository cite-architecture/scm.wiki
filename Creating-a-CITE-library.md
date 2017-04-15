(For complete information on how to create a `CiteLibrary` programmatically, see the API documentation.)


## Overview

The simplest way to create a `CiteLibrary` is from a data in CITE Exchange format (CEX). If `cex` is a string of data in CEF format, then you can create a new library like this:

    val citeLibrary = CiteLibrary(cex)

This functionality is identical on Javascript and JVM platforms.

In the JVM only, you can directly create a library from a file using the `CiteLibrarySource` object. If `cexfilename` is the name of a file with data in CEX format, then you can create a `CiteLibrary` with the `fromFile` function like this:

    val val citeLibrary = CiteLibrarySource.fromFile(cexfilename)

## CEX and `CiteLibrary`

To quote the  CEX specification,

> The CITE Exchange format is a plain-text, line-oriented data format for serializing citable content following the models of the CITE Architecture. Distinct types of content are grouped in separate labelled blocks ... so that a single CEX source can integrate any content citable in the CITE Architecture.


CEX is a very flexible format:  all blocks are optional, but to instantiate a CITE library, the CEX source *must* include  a`#!citelibrary` block.  You can find the full specification [here](https://github.com/cite-architecture/citedx/blob/master/docs/CEX.md), but 


- to include a TextRepository in the Library, must include *both* a `#!ctscatalog` and a `#ctsdata` block.


Code examples:




## Examples of CEX files
- link to example CEX files in `jvm/src/test/resources`


