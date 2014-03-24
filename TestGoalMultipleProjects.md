# How to run multiple projects with the test goals

**TODO documentation to be improved**


## With SmartBear plugin implementation

You have the following solutions
* multiple executions with each project: http://www.soapui.org/forum/viewtopic.php?f=14&t=5381#p37338 or http://www.soapui.org/forum/viewtopic.php?f=1&t=3832&p=15479#p17252
* a maven module per soapui project: http://www.soapui.org/forum/viewtopic.php?f=5&t=15747&p=37483&hilit=maven#p37483

In both cases, you need to set the `testFailIgnore` parameter to true to be sure all projects run. Because of this, you cannot know if some projects fail (or you must develop something to detect this)


## With maven-soapui-extension

Use 
* multiple executions of the `test` goal
* run the [`test-multi` goal](Goals#test-multi) and configure the all the projects you want to test

In all cases, set the `testFailIgnore` parameter to true and also configure the `test-verify` goal provided by the maven-soapui-extension-plugin. This let you run all projects and fail the build if one project failed.

For instance, see this [integration test](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/master/src/it/test-verify_goal/sucessfull_and_failing_projects/pom.xml)



## Generating reports

TODO to be confirmed
* Use surefire-report as I describe in this [soapui post](http://www.soapui.org/forum/viewtopic.php?f=14&t=5381&p40095)
* modify the integration test above to prove this