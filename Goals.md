This page provides information about plugin goals (please also have a look on the [[Tips]] page)
* [Standard goals](#std-goals)
* [Additional goals](#extra-goals)

**Note on soapui logs**  
Please have a look on the [Tips page](Tips#wiki-log-config) as maven-soapui-extension-plugin fix some soapui logs bugs




## <a id="std-goals"></a>Standard goals

Standard goals are goals that are also available in the SmartBear plugins. See the [soapui documentation](http://www.soapui.org/Test-Automation/maven-2x.html#5-plugin-settings) for more information.  
Here are some additional information (missing from the official documentation or added by the maven-soapui-extension-plugin)


### test

**Additional parameters**


| Name           | Type    | Since   | Description                              |
| -------------- | ------- | ------- | ---------------------------------------- |
| runnerType     | String  | 4.5.1.1 | The type of runner. `OSS` for the open source runner, `PRO` for the soapui-pro runner. Default value is: `PRO`. |


**Standard parameters**

skip: undocumented (see http://www.soapui.org/forum/viewtopic.php?f=13&t=13550)
Tests are skipped if the skip option is set to true or if the "maven.test.skip" system property is set to true.
These apply to both open source and pro version of the maven plugin.

interactive: undocumented (to be confirm by looking on the plugin.xml file). TODO description + create a post in the soapui forum

openReport (PRO): undocumented

environment (since 4.5 in soapui PRO): undocumented (see http://www.soapui.org/forum/viewtopic.php?f=2&t=14749)

from code (to be confirmed)
* runner.setEnableUI(this.interactive);
* runner.setOpenReport(this.openReport); PRO

### security-test
undocumented for 4.0.x and 4.5.x (see http://www.soapui.org/forum/viewtopic.php?f=13&t=13549&p=33109)

TODO describe


## <a id="extra-goals"></a>Additional goals

### test-verify
This goal checks if previous call of the "test" goal has detected soapui failures. If so, it fails the build.  
This goal has no parameters.  
Since: 4.0.0.2

**Use cases**

It is needed when you
* want to [launch multiple projects with the test goal](TestGoalMultipleProjects).
* do not want to fail the build immediatly after the tests have been executed, for instance when you want to perform post-processing (shutting down server, ...) before failing the build.

In the latter case, you run the test goal (in integration-test phase), do you post processing (in post-integration-test phase) and then launch the test-verify goal (in post-integration-test phase).

See also this [example](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/master/src/it/test-verify_goal/one_failing_project/pom.xml)

### convert-project
This goal converts
* a composite project into a standard project
* a standard project into a composite project

Since: 4.5.1.1

**Use cases**

Sometime, a composite project is not supported by a runner whereas the standard project is supported (MockService?)  
You may want to preprocess the project as a standard one as [this user](http://www.soapui.org/forum/viewtopic.php?f=2&t=11343)  
In maven-soapui-extension-plugin, this goal has been used to create composite projects used in integration tests

**Required Parameters**

| Name           | Type    | Description                              |
| -------------- | ------- | ---------------------------------------- |
| inputProject   | File    | The path to the project to be converted. |
| outputProject  | File    | The path to the converted project.       |


**Optional Parameters**

| Name           | Type    | Description          |
| -------------- | ------- | -------------------- |
| conversionType | String  | The type of conversion. `TO_STANDARD` to convert a composite project into a standard one, `TO_COMPOSITE` to convert a standard project into a composite one. Default value is: `TO_STANDARD`. |

See also this [example](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/master/src/it/convert-project_goal/standard-to-composite/pom.xml)
