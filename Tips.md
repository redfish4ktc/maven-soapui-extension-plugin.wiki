
### Avoid log warnings at startup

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




### External libraries

Don't use them, add maven dependencies to plugin declaration instead.
This is documented (see http://www.soapui.org/Test-Automation/maven-2x.html#6-full-example to know how to add mysql jdbc driver) but the documentation does not instead on it.



### Log configuration

Configure the destination directory for all log files by setting the "soapui.logroot" property.
Note: the standard soapui plugin does not honor this configuration for groovy logs but the maven-soapui-extension-plugin does (see [#6](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/6)).

Do the following (the trailing / is a mandatory in the log output directory)

```xml
<plugin>
  <groupId>com.github.redfish4ktc.soapui</groupId>
  <artifactId>maven-soapui-extension-plugin</artifactId>
  <version>4.0.0.0</version>
  <configuration>
    <soapuiProperties>
      <property>
        <name>soapui.logroot</name>
        <value>${project.build.directory}/soapui/logs/</value>
      </property>
    </soapuiProperties>
  </configuration>
</plugin>
```
