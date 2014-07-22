In this page, you will find undocumented features or information only available in [Soapui forums](http://www.soapui.org/forum/)

* [Using the PRO plugin](#using-the-pro-plugin)
* [Properties parameters of the "test" goal](#properties-parameters)
  * [soapui properties](#soapui-properties)
  * [global properties](#global-properties)
  * [project properties](#project-properties)
  * [testsuite properties](#test-suite-properties)
  * [Configuring properties from external file](#configuring-properties-from-external-file)
* [Avoid log warnings on startup](#avoid-log-warnings-on-startup)
* [Configuring custom listeners](#config-custom-listeners)
* [Configuring custom actions](#config-custom-actions)
* [External libraries](#ext-lib)
* [Log configuration](#log-configuration)
* [Configuring Junit Reports](#config-junit-reports)
* [Jenkins usage](#jenkins)


<!--
TODO: use h2 instead of h3

* [](#)
-->

**NOTE:** in the following, except when mentionned, tips apply to both SmartBear implementations and maven-soapui-extension-plugin


### Using the PRO plugin

**Note**: using the SmarBear OSS plugin (soapui-maven-plugin) or maven-soapui-extension-plugin with runner type `OSS` does not require any SmartBear license as these plugins do not rely on SoapUI Pro features


#### SoapUI PRO Legal Concerns

Legally, you need a dedicated license to run the SmartBear pro plugin (the EULA has changed as it was not needed in the past, modification occurs around Summer 2013).  
Sources:
* [License terms special cases](http://www.soapui.org/About-SoapUI/soapui-faq.html#4-4-license-terms-special-cases)
* Forum posts (others may exist)
  * http://www.soapui.org/forum/viewtopic.php?f=2&t=8669
  * http://www.soapui.org/forum/viewtopic.php?f=2&t=13922
  * http://forum.soapui.org/viewtopic.php?f=1&t=19204
  * http://forum.soapui.org/viewtopic.php?f=5&t=22293

When using maven-soapui-extension-plugin with runner type `PRO` (remember that default runner type is `PRO`), it seems that you also need a license (because the plugin relies on SoapUI PRO)


#### SoapUI PRO Technical Concerns

From a technical point of view, no license check is performed, so it is up to you to verify that you are allowed to run the plugin (currently, apply to both SmartBear implementation and maven-soapui-extension-plugin).



###<a id="properties-parameters"></a> Properties parameters of the "test" goal

**<a id="soapui-properties"></a> soapuiProperties**

`soapuiProperties` parameter sets [System properties](http://docs.oracle.com/javase/tutorial/essential/environment/sysprop.html) used to configure Soapui (see some examples bellow in this page).

Maven plugin configuration
``` xml
  <soapuiProperties>
    <property>
      <name>nameA</name>
      <value>valueA</value>
    </property>
    <property>
      <name>nameB</name>
      <value>valueB</value>
    </property>
  </soapuiProperties>
```


**<a id="global-properties"></a> globalProperties**

`globalProperties` specifies global properties as it can be done in SoapUI GUI (Preferences - Global Properties). These properties can also be set in the settings file (see this [forum post](http://www.soapui.org/forum/viewtopic.php?f=2&t=16886#p39875)) and are overriden by the globalProperties parameter.

Maven plugin configuration (see [Soapui forum](http://www.soapui.org/forum/viewtopic.php?f=2&t=8210&p=23818&hilit=maven+globalproperties#p23818))

``` xml
    <globalProperties>
        <globalProperty>nameA=valueA</globalProperty>
        <globalProperty>nameB=valueB</globalProperty>
    </globalProperties>
```

**<a id="project-properties"></a> projectProperties**

`projectProperties` parameter overrides the values that are already in the project (see [answer of SmartBear support](http://www.soapui.org/forum/viewtopic.php?f=4&t=11280&p=28692&hilit=maven+projectProperties#p28666))

``` xml
<projectProperties>
  <projectProperty>a=valueA</projectProperty>
  <projectProperty>b=valueB</projectProperty>
</projectProperties>
```

**<a id="test-suite-properties"></a> testSuiteProperties**

`testSuiteProperties` parameter is only available in maven-soapui-extension (ie not in SmartBear implementations).

Implementation status:

| Runner Type    | Since   |
| -------------- | ------- |
| OSS            | 4.5.1.3 |
| PRO            | 4.5.1.4 |

This parameter override custom testsuite properties in **all** suites of the project.  
If the property does not exist in the suite, it is created

``` xml
<testSuiteProperties>
  <properties>
    <property>property1=value1</property>
    <property>property2=value2</property>
  </properties>
</testSuiteProperties>
```



#### Configuring properties from external file

**TODO**: IMPROVE DOC (provide example directly instead of just providing a link to SoapUI forums)

It is possible to configure properties from external file for
* project
* testsuite
* testcase
* mockservice

Source: Soapui documentation about [setting properties from the command-line](http://www.soapui.org/Scripting-Properties/working-with-properties.html#2-setting-properties-from-the-command-line)


_**Global properties**_  

See example in the SoapUI forums
* March 2012: http://forum.soapui.org/viewtopic.php?f=5&t=13091


_**Project properties**_  

See example in the SoapUI forums
* April 2014: http://forum.soapui.org/viewtopic.php?f=2&t=23795
* February 2013: http://forum.soapui.org/viewtopic.php?f=5&t=17522

_**Testsuite properties**_  

It is possible to configure test suite properties for a given suite name by providing an external file through the `soapui.properties.<TestSuiteName>` system properties ie using the soapuiProperties parameter

This is confirmed by this [integration test](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/master/src/it/test_goal/testsuite_properties/one-suite-systemProperties-soapui-extension-oss/pom.xml#L43). It works with both SmartBear and maven-soapui-extension implementations (TODO update link to master when feature branch will be merged)

Example: setting properties of the testsuite `TestSuite2`
```xml
  <soapuiProperties>
    <property>
      <name>soapui.properties.TestSuite2</name>
      <value>${basedir}/testsuite2.properties</value>
    </property>
  </soapuiProperties>
```


### Avoid log warnings on startup

If no additional configuration is done, soapui complains about 2 missing folders: ext (for external libraries) and scripts (for externals groovy scripts)
Example
``` log
14:45:21,583 WARN  [SoapUI] Missing folder [/dev/maven-soapui-extension-plugin/target/it/groovy_log_directory/soapui-pro-4.0.0/./ext] for external libraries
```

To avoid this, you need to create the 2 folders and store them at the root of the projects.
Alternatively, create the folders elsewhere (optionaly with another name) and add configuration to the plugin as in the following

``` xml
  <soapuiProperties>
    <property>
      <name>soapui.scripting.library</name>
      <value>${basedir}/it/soapui/groovy_scripts</value>
    </property>
    <property>
      <name>soapui.ext.libraries</name>
      <value>${basedir}/it/soapui/ext</value>
    </property>
  </soapuiProperties>
```

Note that `soapui.scripting.library` is only releavant when using a PRO runner as external scripting is only a PRO feautre.

###<a id="config-custom-listeners"></a> Configuring custom listeners
Solution found in the [soapui forum](http://www.soapui.org/forum/viewtopic.php?f=5&t=8051&p=33088#p23337)

Configure the path to your listeners directory with

``` xml
  <soapuiProperties>
    <name>soapui.ext.listeners</name>
    <value>${basedir}/it/soapui/listeners</value>
  </soapuiProperties>
```

Also add your listener jar dependency to soapui external libraries folder or as dependency of the plugin. See this [soapui forum thread](http://www.soapui.org/forum/viewtopic.php?f=5&t=8051&p=33061#p23394)


###<a id="config-custom-actions"></a> Configuring custom actions

Configure the path to your actions directory with

``` xml
  <soapuiProperties>
    <name>soapui.ext.actions</name>
    <value>${basedir}/it/soapui/actions</value>
  </soapuiProperties>
```

Also add your action jar dependency to the soapui external libraries folder or as dependency of the plugin.


###<a id="ext-lib"></a> External libraries

Even if it is possible to configure a path to let soapui use external jars (see the [previous tip](#wiki-avoid-warnings-startup)), there is a better way.

You should add maven dependencies to the plugin declaration instead. That way, you let maven manage dependencies resolution and avoid extra tasks to copy dependencies in the ext directory.
The SmartBear documentation provide an example which shows how to [add the mysql jdbc driver](http://www.soapui.org/Test-Automation/maven-2x.html#6-full-example).


### Log configuration

Soapui uses log4j 1.x to produce logs.

#### Using the default configuration

Soapui ships a default log4j configuration which produces by default several files in the project base directory and it is also possible to configure the log destination directory.   
**Warnings**: the smartbear soapui plugin (both open source and pro versions) does not honor this configuration for groovy logs from at least 3.6.1 to 4.6.4 (this is fixed in 5.0.0) but the maven-soapui-extension-plugin does (see [#6](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/6)).

**Default log directory**

_**SmartBear implementation**_  
Logs are generated in ```${project.basedir}```

_**maven-soapui-extension-plugin**_  
Logs are generated in ```${project.build.directory}/soapui/logs/``` for the following goals
  * 'convert-project' since 4.5.1.1 (see [#25](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/25))
  * 'mock' since 4.5.1.2 (see [#19](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/19))
  * 'test' since 4.0.0.1 (see [#5](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/5))
  * 'test-multi' since 4.6.3.1 (inherited from the 'test' goal)
  * 'test-verify' only produces maven logs

For other goals, logs are generated in the same directory as the Smartbear implementation does.

**Configuring log directory**

To configure the log destination directory, you have to set the "soapui.logroot" property.
Do the following (the trailing / character is a mandatory in the log output directory path)

```xml
    <soapuiProperties>
      <property>
        <name>soapui.logroot</name>
        <value>${project.build.directory}/soapui/my_custon_logs/</value>
      </property>
    </soapuiProperties>
```

**Cleaning log generated in project base directory**

Some log files are generated in the project base directory
  - maven-soapui-extension-plugin: no log output directory configured for goals other than these which have a default log directory (see above)
  - smartbear plugin: no log configuration or with log configuration ('groovy.log bug')

In this case, configure the maven-clean-plugin to clean those logs file

```xml
<plugin>
  <artifactId>maven-clean-plugin</artifactId>
  <configuration>
    <filesets>
    <fileset>
      <directory>${project.basedir}</directory>
      <includes>
      <include>*.log</include>
      </includes>
      <followSymlinks>false</followSymlinks>
    </fileset>
    </filesets>
  </configuration>
</plugin>
```



#### Providing your own log4j configuration file

You can also override the default log configuration by providing a 'soapui-log4j.xml' file in the project base directory. This works both with smartbear plugins (open source and pro) and maven-soapui-extension-plugin.
See an integration test for instance [this one with maven-soapui-pro 4.5.1](https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/it/test_goal_log_configuration/custom_log4j_file/soapui-pro-4.5.1)

**TODO** explain how to provide a log4j configuration file that is not stored in the basedir by setting the right java system property `soapui.log4j.config` (see [soapui surefire config](https://github.com/SmartBear/soapui/blob/41542c897f44a84543f97dcc3de4f3595c359d65/soapui/pom.xml#L89) or the [SoapUI forum](http://forum.soapui.org/viewtopic.php?f=13&t=17250&hilit=SoapUI+overwrites+and+closes+log4j+settings))


### <a id="config-junit-reports"></a>Configuring Junit Reports

**Important note**: this feature is only available in maven-soapui-extension-plugin

When setting the `junitReport` parameter to `true` in the `test` or `security-test` goal, Soapui generates xml files in Junit format (for both successfull and failing tests). These xml files can be used to generate various reports (html, jenkins reports, ...).

The content of the xml files is generated by an instance of a JunitReportCollector class (or subclass). In maven-soapui-extension-plugin, it is possible to configure which class is used as JunitReportCollector by setting the `soapui.junit.reportCollector` java system property.
If not set, the plugin will use a default implementation.

To get more information about how it works, see [#58](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/58)


**Rationale**

Some users in the Soapui forums have requested to be able to improve the default junit reports.  
For more information, see [#42](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/42)

**Example**

To use it, add the following configuration to the plugin in your pom

```xml
<soapuiProperties>
  <property>
     <name>soapui.junit.reportCollector</name>
     <value>my.company.MyJunitCollector</value>
  </property>  
</soapuiProperties>
```

If you want to use a JunitCollector which is not packaged in maven-soapui-extension-plugin, do not forget to [add the dependency to the plugin declaration](#ext-lib)


**Goals supporting the feature**

Remember, this feature is only available in maven-soapui-extension-plugin

| Goal           | Runner Type    | Since   |
| -------------- | -------------- | ------- |
| test           | OSS            | 4.5.1.4 |
| test           | PRO            | 4.5.1.4 |
| security-test  | OSS            | N/A (see [#60](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/60))    |
| security-test  | PRO            | N/A (see [#61](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/61))    |


**Available Junit Reports**

These are available direcly with the plugin 

| Class                                                         | Since    | Description   |
| ------------------------------------------------------------- | ---------| ------------- |
|com.eviware.soapui.report.JUnitSecurityReportCollector         | All      | Default implementation, as in the SmartBear plugins |
|org.ktc.soapui.maven.extension.impl.report.NoOpReportCollector | 4.5.1.4  | example of a custom JunitReportCollector (which does nothing), mainly for testing purpose (see the [integration tests](https://github.com/redfish4ktc/maven-soapui-extension-plugin/tree/master/src/it/test_goal/report_collector_system_property) related to this feature) |

Outside the plugin

* http://www.soapui.org/forum/viewtopic.php?f=2&t=20827

### Jenkins

**DOC IN PROGRESS**

Here are some tips when running the `test` goal and the `test-multi` goal (maven-soapui-extension-plugin only) and you want to get test results displayed in Jenkins and that Jenkins detect test failures

Note: this may also apply to hudson (feedback appreciated)

Main idea is to configure SoapUI to ignore failures and let Jenkins detect them (see https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/72#issuecomment-25577410)
You also have to set the `junitReport` to `true` to let the SoapUI plugin generate junit xml files (which are then used by jenkins for report and failures detection)


links
* running several projects (test with several executions or test-multi
  * https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/41#issuecomment-25584651
* maven job with the pro implementation
  * use the `junitHtmlReport`, see  [#45](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/45) (maven-soapui-extension-plugin only)
* error detections and `test-verify` goal, see [#72](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/72). When using this goal, the maven build failed so the job execution is marked as 'error' in Jenkis
* from SoapUI forums
  * http://forum.soapui.org/viewtopic.php?f=2&t=23369
  * http://forum.soapui.org/viewtopic.php?f=2&t=23390
  * http://forum.soapui.org/viewtopic.php?f=13&t=17698