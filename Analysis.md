Jareento supports the efficient analysis of (large) Java software systems. Various tools collect information of the system and store the data persistently to be used for subsequent, custom analysis steps.

# Access the Analysis API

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

# Project Configuration

Before you start an analysis you need to specify "what" you want to analyse. To do so you create a 
`JavaAnalysisProjectConfiguration` that includes information like where the Java source code is 
located to be analysed, what are dependencies to consider etc..

The following blocks contains an example how a `JavaAnalysisProjectConfiguration` may be created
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