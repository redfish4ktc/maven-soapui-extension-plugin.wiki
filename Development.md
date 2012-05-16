


### Tips

**Launching selected integration tests of the plugin**

See http://maven.apache.org/plugins/maven-invoker-plugin/usage.html)

mvn invoker:run -Dinvoker.test=test_goal_skip_option/soapui-pro-current*


### Tasks to do when upgrading soapui version

* check if extra dependencies are still needed
* check if the standard implementation of TestMojo and the plugin.xml file have changed. If so, update the corresponding file
* plugin.xml: do not forget to add extra dependencies manually



### Deploy configuration

settings.xml
* add sonatype servers to the file
* encrypt password for the servers (see http://maven.apache.org/guides/mini/guide-encryption.html)


### Release

See [the Release page](https://github.com/redfish4ktc/maven-soapui-extension-plugin/wiki/Release)