---
Comparsion
---


| Specification                        | Ant                                                               | Maven                                               | Gradle                                                                                                             |
|--------------------------------------|-------------------------------------------------------------------|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| <b>formal conventions</b>            | Doesn’t have formal conventions like  project directory structure | has conventions convention over configuration       | Has conventions  convention over configuration                                                                     |
| <b>Type of file</b>                  | XML                                                               | XML                                                 | DSL(domain-specific language) either Groovy or kotlin                                                              |
| <b>Build Steps </b>                  | Targets                                                           | Phases                                              | Tasks For example: <br>task copyDependencies(type: Copy) { from configurations.compile into 'dependencies' }       |
| <b>Steps</b>                         | Slow                                                              | Better than ANT slower than Gradle                  | Fast due to incremental builds                                                                                     |
| <b>Support for advanced analysis</b> | No support                                                        | Provides support   (build scan at scans.gradle.com) | Provides support   (build scan at scans.gradle.com)                                                                |
| <b>Flexiblity to other languages</b> | No                                                                | No                                                  | Can be used in multiple languages like Java,C++,Scala,Kotlin                                                       |
| <b>Dependency customization</b>      | No                                                                | Only version customization is allowed               | Can customize  scope,rules                                                                                         |
| <b>Dependency support</b>            | Apache Ivy as a subproject to implement dependency support        | Built in support                                    | Built in Support                                                                                                   |
| <b>Plugin support</b>                |                                                                   | Supports                                            | Supports                                                                                                           |
| <b>Compilation</b>                   |                                                                   | Needs compilation                                   | Compilation of java takes place by using plugins                                                                   |
| <b>Build cache</b>                   |                                                                   | No build cache                                      | Build cache(It avoids the work by tracking input and output tasks and only runs the tasks that have been changed.) |
| <b>Lifecycle</b>                     | No lifecycle                                                      | -   <b>validate</b>- validate the project is correct and all necessary information is available <br>- <b>compile</b>- compile the source code of the project <br>-   <b>test</b>- test the compiled source code using a suitable unit testing framework. These tests should not require the code be packaged or deployed <br>-   <b>package</b>- take the compiled code and package it in its distributable format, such as a JAR.<br>-   <b>verify</b>- run any checks on results of integration tests to ensure quality criteria are met<br>-   <b>install</b>- install the package into the local repository, for use as a dependency in other projects locally <br>-   <b>deploy</b>- done in the build environment, copies the final package to the remote repository for sharing with other developers and projects.|* <b>Initialization</b><br>-	Gradle tries to identify all projects in build process <br>-	It looks for settings.gradle file  to identify all projects (if multiprojects many buildscripts)(else settings file is optional)<br>-	It creates the instance of gradleproject(org.gradle.api.Project) instance corresponding to each projects <br>* <b>Configuration</b> <br>-   For the project instance created build script will execute <br>-  Gradle looks for the tasks with names equal to those passed as cmd line args if found it executes as separate build<br> *  <b>Execution</b> <br> this phase creates the execution of tasks related to packaging(jars)|


---
Advantages of gradle
---
1.  flexibility to other languages( can be used in java,c++,kotlin projects)
2.  manage repo from sources like (maven central,maven local,Jcenter,filesystem) cache it locally and use it for next builds
3.  customize the dependencies (in maven only version can be customized)(gradle customize  scope,rules)
4.  great performance   
    *   Incremental builds it keeps track of all the tasks that were already run for a particular build process and it only processes those files that have changed recently.
    *   Build cache  -uses build output of other builds which uses same i/p
    *   Daemon process – a long living process that keeps the build info in memory


---
Commands for gradle
---

| spec                                                 | cmd                                                                                                      |
|------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Creating gradle project                              | gradle init                                                                                              |
| See gradle tasks                                     | gradle tasks –all                                                                                        |
| Execute the task in gradle                           | gradle “taskname”   (for ex: gradle firstTask / gradle fT ) ie shorthand notation for tasks in camelcase |
| Clean                                                | Gradle clean                                                                                             |
| Create jar                                           | Gradle jar                                                                                               |
| Run as a CLI application                             | Gradle runs                                                                                              |
| Force the gradle to do build,compile,run             | Gradle --rerun-tasks                                                                                     |
| Build project                                        | Gradle build                                                                                             |
| Do the task for a particular module in multi project | Gradle :”modulename”:clean                                                                               |

