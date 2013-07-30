# Information about releases 4.0.1.x

Releases 4.0.1.x are based on soapui 4.0.1. They contain all features of plugin 4.5.1.4.   
Except if new issue is found in this version, it is not planned to make any further developments for this version as efforts are concentrated on the last available soapui version.


## maven-soapui-extension-plugin fix details

SmartBear maven-soapui-pro-plugin 4.0.1 is not usable because of an issue with the soapui jar deploy in the soapui maven repository.
Releases 4.0.1.x fix this issue. For detailled information about the cause of the problem, see issue [#9](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/9).

Releases 4.0.1.x used a repackaged soapui 4.0.1 jar that has been [deployed on Maven central](http://search.maven.org/#artifactdetails|com.github.redfish4ktc.soapui|soapui|4.0.1.0|jar). Basically, this new jar is the same than the one in the soapui repository except that it is not signed. 




## Make SmartBear maven-soapui-pro-plugin work

You can make the SmartBear pro plugin 4.0.1 by doing the following
The idea is to used the unsigned soapui jar as drop replacement of the signed one when using the plugin.

Configure your environment (you only need to do this once)
* retrieve the pom and jar of soapui 4.0.1 that have been [deployed on Maven central](http://search.maven.org/#artifactdetails|com.github.redfish4ktc.soapui|soapui|4.0.1.0|jar)
* manually modify the pom: set groupId to `eviware`
* put the jar and pom in your maven local repository or in your repository manager; files must be located in the `eviware/soapui` folder

Update each pom that uses the plugin, like in the following
```xml
      <plugin>
        <groupId>eviware</groupId>
        <artifactId>maven-soapui-pro-plugin</artifactId>
        <version>4.0.1</version>
...
        <dependencies>
          <!-- force use of unsigned soapui -->
          <dependency>
            <groupId>eviware</groupId>
            <artifactId>soapui</artifactId>
            <version>4.0.1.0</version>
          </dependency>
        </dependencies>
      <plugin>
```
