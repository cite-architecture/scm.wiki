
To use `scm` in your own code or in scripts, import both `edu.holycross.shot.ohco2._` (available from jcenter), and `edu.holycross.shot.hocuspocus._`. 

These are available from the nexus repository at beta.hppc.uh.edu.  E.g., with sbt, include these resolvers in your build file:

    resolvers += Resolver.jcenterRepo,
    resolvers += "beta" at "http://beta.hpcc.uh.edu/nexus/content/repositories/releases"


and then


        "edu.holycross.shot" % "hocuspocus" % "2.1.5"

"edu.holycross.shot.cite" %%% "xcite" % "2.2.3",
        "edu.holycross.shot" %%% "ohco2" % "8.0.0",
        "edu.holycross.shot" %%% "citeobj" % "0.1.0",
        "edu.holycross.shot" %%% "cex" % "2.0.0"