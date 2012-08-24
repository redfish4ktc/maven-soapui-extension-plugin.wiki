This page provide information about plugin goals

see
* [Standard goals](#std-goals)
* [Additional goals](#extra-goals)

**Note on soapui logs**: please have a look on the [Tips page](Tips#wiki-log-config) as maven-soapui-extension-plugin fix some soapui logs bugs




## <a id="std-goals"></a>Standard goals

Standard goals are taken from eviware plugins. See [documentation](http://www.soapui.org/Test-Automation/maven-2x.html#5-plugin-settings) for more information.  
Here are some additional information (missing from the official documentation or added by the maven-soapui-extension-plugin)




### test

skip: undocumented (see http://www.soapui.org/forum/viewtopic.php?f=13&t=13550)
Tests are skipped if the skip option is set to true or if the "maven.test.skip" system property is set to true.
These apply to both open source and pro version of the maven plugin.

interactive: undocumented (to be confirm by looking on the plugin.xml file). TODO description + create a post in the soapui forum


### security-test
undocumented for 4.0.x and 4.5.x (see http://www.soapui.org/forum/viewtopic.php?f=13&t=13549&p=33109)
TODO describe


## <a id="extra-goals"></a>Additional goals

### test-verify
This goal check if previous call of the "test" goal detects soapui failures. If so, it fails the build.  
It is usefull when you do not want to fail the build when performing soapui tests expecially if some post processing need to be done after the tests have been performed. 
This goal has no parameters.  

For more information, see documentation about [launching multiple projects with the test goal](TestGoalMultipleProjects).