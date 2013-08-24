* [Tasks to do when upgrading soapui version](#tasks_upgrade_soapui_version)
* [Deploy configuration](#deploy_configuration)
* [Release](#release)
* [Tips](#release_tips)
 * [Integration tests](#integration_tests)


## <a id="tasks_upgrade_soapui_version"></a>Tasks to do when upgrading soapui version

* check what is the minimum java version supported by soapui (for example, soapui 3.6.1 needs java 5+, soapui 4.0.0 needs java 6+)
* check if extra dependencies are still needed (should not be needed anymore starting from soapui 4.5.2)
* check if the SmartBear implementation of Mojos have changed. If so, update the corresponding class
* migrate the plugin.xml file:
  * take the file from the soapui pro plugin
  * add all customization previously done (they are marked as comments in our file)
* check version of dependencies that are declared in our plugin with regular maven coordinates (see pom.xml for more details about why we need to do this). Update them if they have changed in SmartBear implementation
* "fix dependencies" integration tests
  * skip test of the previous version
  * add test for the new version (SmartBear pro plugin only)


## <a id="deploy_configuration"></a>Deploy configuration

See the [deploy shared resources](https://github.com/redfish4ktc/redfish4ktc-maven-parent/wiki#wiki-deploy_configuration)


## <a id="release"></a>Release

See the [release shared resources](https://github.com/redfish4ktc/redfish4ktc-maven-parent/wiki#wiki-release)



## <a id="release_tips"></a>Tips

**Building**

    $ mvn clean install

**Eclipse configuration**

A java formatter (and other stuff) is [available](https://github.com/redfish4ktc/ide-config/tree/master/eclipse)

**Accessing the "eviware" repository**

Starting from 4.0.0.2, you can use the 'declareRepositories' profile to access to the repository

    $mvn clean verify -P declareRepositories


#### <a id="integration_tests"></a>Integration tests

To launch integration tests, use the "runIT" profile (since 4.0.0.2)

**Launching selected integration tests of the plugin**

See http://maven.apache.org/plugins/maven-invoker-plugin/usage.html

    $ mvn invoker:run -P runIT -Dinvoker.test=test_goal_skip_option/soapui-pro-4.5.1-skip-option/**/pom.xml

To build the whole project and launch a selection of tests

    $ mvn clean verify -P runIT -Dinvoker.test=test_goal_errors_logging/ignore_errors/**/pom.xml


**Integration tests configuration**

Starting from 4.0.0.1, you can use more than 1 thread to run the tests (thank to maven-invoker-plugin 1.6) by using the 'invokerParallelThreads' option

    $ mvn clean verify -P runIT -DinvokerParallelThreads=3

**Skipping integration tests**

Set the 'invoker.skip' option to true:

    $ mvn clean verify -P runIT -Dinvoker.skip=true