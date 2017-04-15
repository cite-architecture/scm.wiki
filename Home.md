# CITE library manager: overview

A `CiteLibrary` contains metadata about a repository, and may optionally contain `TextRepository` or other CITE repository objects.  Create a `CiteLibrary` from text formatted in CITE Exchange (`cex`) format, or (in a JVM environment) use a `CiteLibrarySource` to create a `CiteLibrary` from a file in `.cex` format.  See [examples](https://github.com/cite-architecture/scm/wiki/Creating-a-CITE-library).

In the JVM subproject, the `LocalFileConverter` can create CEX representations of repositories from local files.  For texts, the  `LocalFileConverter` can create either a `TextRepository` object or a CEX strings from XML text files cataloged with a CTS TextInventory and CitationConfiguration file. See [examples](text_repositories)

To configure your sbt build to use `scm`, see [these guidelines](Configuration).