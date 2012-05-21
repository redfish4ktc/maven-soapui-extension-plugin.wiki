Content
----------
This plugin adds new features and bug fixes to the eviware maven-soapui-pro-plugin/maven-soapui-plugin and can be used as a drop replacement of these plugins.
Please also check the [Tips](https://github.com/redfish4ktc/maven-soapui-extension-plugin/wiki/Tips) for plugin configuration.

It will be deployed in Central thanks to Sonatype OSS Repository Hosting Service.


Usage
----------

In your pom replace
``` xml
    <plugins>
      <plugin>
        <groupId>eviware</groupId>
        <artifactId>maven-soapui-pro-plugin</artifactId>
        <version>4.0.0</version>
        ...
      </plugin>
      ...
```

with
``` xml
    <plugins>
      <plugin>
        <groupId>com.github.redfish4ktc.soapui</groupId>
        <artifactId>maven-soapui-extension-plugin</artifactId>
        <version>4.0.0.0</version>
        ...
      </plugin>
      ...
```

**Important note**: the plugin depends on soapui jars, so you must be able to access dependencies from eviware repository.
This means you need to add eviware repository (or a proxy of it via your repository manager) to your plugin repository settings (see http://www.soapui.org/Test-Automation/maven-2x.html#1-basic-configuration)

**Early access**: if you want to try snapshots, you need to have access to the [sonatype snapshot repository](https://oss.sonatype.org/content/repositories/snapshots/) or browse https://oss.sonatype.org/content/repositories/snapshots/com/github/redfish4ktc/

Roadmap
----------
* improve the test goal to manage several soapui projects
* add a goal for generating war from mock services


Change Log
----------
### [4.0.0.0](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues?milestone=1&page=1&state=closed) (in progress)

- [#1](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/1) [test goal] skip running the tests should log a message
- [#6](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/6) groovy.log destination directory should be configurable
- [#7](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/7) add missing dependencies to maven-soapui-plugin 4.0.x