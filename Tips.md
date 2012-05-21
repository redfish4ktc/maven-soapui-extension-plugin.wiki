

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
