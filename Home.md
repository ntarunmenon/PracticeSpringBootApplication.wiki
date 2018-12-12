## Things which needs to be improved and have not been attended to due to time constraints.

### The integrationTest api

* This api is not fully functional.
* Even though the recommendation is to **_You can run automated integration tests against your API using /integrationTest endpoint_**, I could not find a simple way to trigger maven fail-safe integration tests from an API.
* I have considered using [maven invoker](https://maven.apache.org/shared/maven-invoker/usage.html), however this approach would be too complex/time consuming.
* Since I could not find a simple solution to trigger automatically my integration tests I have done it by invoking api using `RestTemplate` which I dont find a satisfactory solution.

### More unit and integration tests are needed

* Again due to a lack of time I have not gone down the usual route of writing functionality and tests at the same time.
* The tests I have written is intended to give an idea of how I would approach testing rather than a comprehensive test package.

### For error status codes the example values are not being displayed properly. 

* As seen in screen shot below the example values in case of errors are not being displayed properly. 

[[https://github.com/ntarunmenon/PracticeSpringBootApplication/blob/master/wiki/images/exampleValue.png]]

### Could Spring rest docs be a better alternative ?

* I do not like the approach of having to document API error codes separately in an annotation and would have liked to explore if spring rest docs would have been a better alternative.