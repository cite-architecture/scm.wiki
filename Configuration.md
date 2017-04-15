
To use `scm` in your own code or in cripts, import both `edu.holycross.shot.ohco2._` (available from jcenter), and `edu.holycross.shot.hocuspocus._`, available from the nexus repository at beta.hppc.uh.edu.  E.g., with sbt, include these resolvers in your build file:

    resolvers += Resolver.jcenterRepo,
    resolvers += "beta" at "http://beta.hpcc.uh.edu/nexus/content/repositories/releases"