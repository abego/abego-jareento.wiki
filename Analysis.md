Jareento supports the efficient analysis of (large) Java software systems. Various tools collect information of the system and store the data persistently to be used for subsequent, custom analysis steps.

# Analysis API

Use `JavaAnalysisAPI` to access Jareento's analysis features.

`JavaAnalysisAPI` is provided as a Java service, i.e. you may use code like the following to get access to the API:

```
import org.abego.jareento.javaanalysis.JavaAnalysisAPI;

import static org.abego.commons.util.ServiceLoaderUtil.loadService;

public class ClassUsingTheJavaAnalysisAPI {
    private final JavaAnalysisAPI javaAnalysisAPI = loadService(JavaAnalysisAPI.class);
    ...
}
```

The field `javaAnalysisAPI` will later be used to access the API methods.

# `JavaAnalysisProject`

A central term when doing Java analysis with Jareento is the `JavaAnalysisProject`. This
entity holds analysis information collected from a given set of source code and dependencies.
It is your main "entry point" to access analysis information.

# Project Configuration

Before you start an analysis you need to specify "what" you want to analyse, i.e. what should be part
of your `JavaAnalysisProject`. To do so you create a `JavaAnalysisProjectConfiguration` that includes 
information like where the Java source code to analyse is located, what dependencies need to be considered etc..

The following block contains an example how to create a `JavaAnalysisProjectConfiguration`
when the code to analyse is in a Maven project.

```
String projectName = ...;    // every configuration gets a name, for later reference. Must follow the (Java) identifier syntax.
File projectDirectory = ...; // the Maven project directory, i.e. the directory containing the `pom.xml` file
File srcDir = ...;           // the directory containing the source code to analyse, typically "src/main/java" in the projectDirectory

JavaAnalysisProjectConfiguration projectConfiguration =
        javaAnalysisAPI.newJavaAnalysisProjectConfiguration(
                        projectName,
                        directory,
                        new File[]{srcDir});
```
(Other `JavaAnalysisProjectConfiguration` factory methods exist in case the source code to analyse is not
part of a Maven project. See `JavaAnalysisAPI`'s JavaDoc for details.)

# Storage

Once you have created a `JavaAnalysisProjectConfiguration` you need to specify where information collected
on the `JavaAnalysisProject` should be stored. By default, Jareento puts the information in a storage 
directory in the local filesystem. With code like this you specify the necessary details:

```
File storageDir = ...; // the directory to use for the storage 
JavaAnalysisProjectStorage storage =
        javaAnalysisAPI.javaAnalysisProjectStorage(storageDir.toURI());
```
Notice: you may use the same storage for multiple projects.

