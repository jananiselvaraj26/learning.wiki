# Advantages of gradle

1.  flexibility to other languages( can be used in java,c++,kotlin projects)
2.  manage repo from sources like (maven central,maven local,Jcenter,filesystem) cache it locally and use it for next builds
3.  customize the dependencies (in maven only version can be customized)(gradle customize  scope,rules)
4.  great performance   
    *   Incremental builds it keeps track of all the tasks that were already run for a particular build process and it only processes those files that have changed recently.
    *   Build cache  -uses build output of other builds which uses same i/p
    *   Daemon process – a long living process that keeps the build info in memory