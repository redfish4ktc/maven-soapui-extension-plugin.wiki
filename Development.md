* [Tasks to do when upgrading soapui version](#tasks_upgrade_soapui_version)
* [Deploy configuration](#deploy_configuration)
* [Release](#release)
* [Tips](#release_tips)
 * [Integration tests](#integration_tests)


## <a id="tasks_upgrade_soapui_version"></a>Tasks to do when upgrading soapui version

* check if extra dependencies are still needed
* check if the standard implementation of TestMojo and the plugin.xml file have changed. If so, update the corresponding file
* plugin.xml: do not forget to add extra dependencies manually
* add integration tests for the new version (see https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/it/test_goal_skip_option for instance). This usually shows that the standard plugin needs a fix and let us identify behaviour modifications when upgrading.
* check what is the minimum java version supported by soapui (for example, soapui 3.6.1 needs java 5+, soapui 4.0.0 needs java 6+)

## <a id="deploy_configuration"></a>Deploy configuration

settings.xml
* add sonatype servers to the file
* encrypt password for the servers (see http://maven.apache.org/guides/mini/guide-encryption.html)


## <a id="release"></a>Release

We use the maven-release-plugin to release the project and follow https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

### Maven version

Even if the build supports previous maven versions, use maven 3 to perform the release.

### What to do
Follow the procedure: 
* execute 'mvn release:prepare release:perform' 
* [promote](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8.ReleaseIt) the artifact from staging in Sonatype repository (TODO: add info about the use of the plugin, see nexus ref guide)
* all git operations have been made locally, so we need to push them by executing (at least) 'git push && git push --tags'


### Release tips

##### testing your configuration for the release

expecially to check gpg configuration and generate gpg signatures
do a dry run
use the profile release from Sonatype:

    $ mvn clean verify -Psonatype-oss-release


##### batch-mode (-B or --batch-mode option)

if a passphrase is configured for the gpg key, there are to choices
* do not used the batch-mode and set the passphrase when maven ask for it
* add an option to the cli. Example: mvn release:perform -Darguments=-Dgpg.passphrase=<<PASSPHRASE>>


##### gpg client on windows

Instead of installing a client to get a gpg.exe executable for the release, configure gpg via "git bash" and make the maven release with "git bash".




### <a id="release_tips"></a>Tips

**Building**

    $ mvn clean install

**Eclipse configuration**

A java formatter is [available](https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/config/eclipse)

**Accessing the "eviware" repository**

Starting from 4.0.0.2, you can use the 'declareRepositories' profile to access to the repository

    $mvn clean verify -P declareRepositories


#### <a id="integration_tests"></a>Integration tests

To launch integration tests, use the "runIT" profile (since 4.0.0.2)

**Launching selected integration tests of the plugin**

See http://maven.apache.org/plugins/maven-invoker-plugin/usage.html

    $ mvn invoker:run -P runIT -Dinvoker.test=test_goal_skip_option/soapui-pro-current*

**Integration tests configuration**

Starting from 4.0.0.1, you can use more than 1 thread to run the tests (thank to maven-invoker-plugin 1.6) by using the 'invokerParallelThreads' option

    $ mvn clean verify -P runIT -DinvokerParallelThreads=3

**Skipping integration tests**

Set the 'invoker.skip' option to true:

    $ mvn clean verify -P runIT -Dinvoker.skip=true
