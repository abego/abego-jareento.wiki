Jareento supports the efficient analysis of (large) Java software systems. Various tools collect information of the system and store the data persistently to be used for subsequent, custom analysis steps.

# `JavaAnalysisAPI`
Use the `JavaAnalysisAPI` to access Jareento's analysis features.

`JavaAnalysisAPI` is provided as a Java service, i.e. you may use code like the following to get access to the API:

```
import org.abego.jareento.javaanalysis.JavaAnalysisAPI;

import static org.abego.commons.util.ServiceLoaderUtil.loadService;

public class ClassUsingTheJavaAnalysisAPI {
    private JavaAnalysisAPI javaAnalysisAPI = loadService(JavaAnalysisAPI.class);
    ...
}
```
