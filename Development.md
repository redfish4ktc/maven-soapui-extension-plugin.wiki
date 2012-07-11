

### Tasks to do when upgrading soapui version

* check if extra dependencies are still needed
* check if the standard implementation of TestMojo and the plugin.xml file have changed. If so, update the corresponding file
* plugin.xml: do not forget to add extra dependencies manually
* add integration tests for the new version (see https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/it/test_goal_skip_option for instance)


### Adding integration tests

Always add a test that use the current version of the soapui plugin to track the current behaviour (usually, shows that the standard plugin needs a fix). This will also let us to identify behaviour modifications when upgrading.

See https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/it/groovy_log_directory for instance.




### Deploy configuration

settings.xml
* add sonatype servers to the file
* encrypt password for the servers (see http://maven.apache.org/guides/mini/guide-encryption.html)


### Release

See [the Release page](https://github.com/redfish4ktc/maven-soapui-extension-plugin/wiki/Release)


### Tips

**Accessing the "eviware" repository**

Use the declareRepositories profile to access to the repository

    $mvn clean verify -P declareRepositories

**Launching selected integration tests of the plugin**

See http://maven.apache.org/plugins/maven-invoker-plugin/usage.html

    $ mvn invoker:run -Dinvoker.test=test_goal_skip_option/soapui-pro-current*

**Integration tests configuration**

Starting from 4.0.0.1, you can use more than 1 thread to run the tests (thank to maven-invoker-plugin 1.6) by using the 'invokerParallelThreads' option

    $ mvn -DinvokerParallelThreads=3 clean verify
