The ```mock-as-war``` goal does not exist in SmartBear plugins. It is available in maven-soapui-extension-plugin starting from version 4.5.1.5 (see [#4](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/4))

**IMPORTANT NOTE:** this goal is currently in beta. Thanks for trying it and providing feedbacks.
New features and improvements are [already planned](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues?labels=goal%3A%3Amock-as-war&milestone=&page=1&state=open).

**Current limitation**: only works with maven 3.0.x  (see [improvement #70](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/70))


***


Summary
* [Use Cases](#use-cases)
* [Usage](#goal-usage)
* Examples
  * [Command line invokation](#example-1-generate-a-war-from-direct-command-line-invokation)
  * [Multi wars generation](#example-2-generate-2-wars-during-a-maven-build-phase)
  * [Attach the generated war to the build](#example-3-attach-the-generated-war-as-maven-artifact-of-the-project)
* [Undocumented Features and known bugs](#undocumented-features-and-known-bugs)
* [Workaround for SmartBear Plugins]( #workaround-for-the-smartbear-plugins)


## Use cases

["Mock As War or Deploy as War"](http://www.soapui.org/Service-Mocking/deploying-mock-services-as-war-files.html) is a feature that let us run the mock services in a servlet container.  
This can be usefull to
* provide a mock to a 3rd party
* use this mock in a integration/qa environment where the real services is not available. The mock is then deploy in a container as a regular application (no need to use/know Soapui)
* provide the mock services as an executable jar to make the mock easier to run (no soapui installed, no need for a servlet container, only a JRE is needed). TODO show it can be done with [tomcat-maven-plugin](http://tomcat.apache.org/maven-plugin-trunk/executable-war-jar.html)


## Goal usage

See the [goal page](Goals#mock-as-war) for more details about the available parameters

### Example 1: generate a war from direct command line invokation

In this case, the war generation is not bound to a build phase and is performed with specific command line `mvn com.github.redfish4ktc.soapui:maven-soapui-extension-plugin:mock-as-war` (TODO: check if soapui:mock-as-war is enough)

_**Pom configuration**_
```xml
<plugin>
  <groupId>com.github.redfish4ktc.soapui</groupId>
  <artifactId>maven-soapui-extension-plugin</artifactId>
  <version>4.6.4.1</version>
  <configuration>
    <projectFile>${project.basedir}/src/soapui/my-soapui-project.xml</projectFile>
    <explodedWarDirectory>${project.build.directory}/soapui/warFolder</explodedWarDirectory>
    <warFile>${project.build.directory}/soapui/warFile.war</warFile>
  </configuration>
</plugin>
```



### Example 2: generate 2 wars during a maven build phase

In this case, the war generation is bound to a build phase and is performed when running the regular build by running `mvn generate-resources`

_**Pom configuration**_
```xml
<plugin>
  <groupId>com.github.redfish4ktc.soapui</groupId>
  <artifactId>maven-soapui-extension-plugin</artifactId>
  <version>4.6.4.1</version>
  <executions>
    <execution>
      <id>mock-as-war-project-1</id>
      <phase>generate-resources</phase>
      <configuration>
        <projectFile>${project.basedir}/src/soapui/my-soapui-project-1.xml</projectFile>
        <explodedWarDirectory>${project.build.directory}/soapui/warFolder1</explodedWarDirectory>
        <warFile>${project.build.directory}/soapui/warFile1.war</warFile>
      </configuration>
      <goals>
        <goal>mock-as-war</goal>
      </goals>
    </execution>
    <execution>
      <id>mock-as-war-project-2</id>
      <phase>generate-resources</phase>
      <configuration>
        <projectFile>${project.basedir}/src/soapui/my-soapui-project-2.xml</projectFile>
        <explodedWarDirectory>${project.build.directory}/soapui/warFolder2</explodedWarDirectory>
        <warFile>${project.build.directory}/soapui/warFile2.war</warFile>
      </configuration>
      <goals>
        <goal>mock-as-war</goal>
      </goals>
    </execution>  
  </executions>
</plugin>
```


### Example 3: attach the generated war as maven artifact of the project

In this case, the war is generated and considered as a project artifact by running `mvn package`

**Important note**: in the pom.xml file, the war generation must be declared prior to artifact attachment if the 2 executions are bound to the same Maven phase.

_**Pom configuration**_
```
<plugins>
  <plugin>
    <groupId>com.github.redfish4ktc.soapui</groupId>
    <artifactId>maven-soapui-extension-plugin</artifactId>
    <version>4.6.4.1</version>
    <executions>
      <execution>
        <id>mock-as-war-generation</id>
        <phase>generate-resources</phase>
        <configuration>
          <projectFile>${project.basedir}/src/soapui/my-soapui-project-1.xml</projectFile>
          <explodedWarDirectory>${project.build.directory}/soapui/warFolder1</explodedWarDirectory>
          <warFile>${project.build.directory}/soapui/warFile1.war</warFile>
        </configuration>
        <goals>
          <goal>mock-as-war</goal>
        </goals>
      </execution>
    </executions>
  </plugin>
  <plugin>
    <groupId>org.codehaus.mojo</groupId>
    <artifactId>build-helper-maven-plugin</artifactId>
    <version>1.9.1</version>
    <executions>
      <execution>
        <id>attach-war-artifact</id>
        <phase>package</phase>
        <goals>
          <goal>attach-artifact</goal>
        </goals>
        <configuration>
          <artifacts>
            <artifact>
              <file>${project.build.directory}/soapui/warFile1.war</file>
              <type>war</type>
            </artifact>
          </artifacts>
        </configuration>
      </execution>
    </executions>
  </plugin>
</plugins>
```



## Undocumented features and known bugs

control the number of request/response stored by the mock
see http://www.soapui.org/forum/viewtopic.php?t=5936

adding additional resources in the war: see http://forum.soapui.org/viewtopic.php?f=2&t=2048

missing xsd in the generated war, absolute/relative paths to xsd
* seems to provide a fix by configuring mockservices in soapui: http://forum.soapui.org/viewtopic.php?f=2&t=8346
* http://forum.soapui.org/viewtopic.php?f=13&t=20657#p46533 (lot of links to other posts)

rest projects
* bug in mockaswarservlet (oss), see http://www.soapui.org/forum/viewtopic.php?f=2&t=15313&p=36664
* dynamic url parameters: code modification provided by a user in the soapui forum, see http://forum.soapui.org/viewtopic.php?f=5&t=20809&p=47910 (same as previous post)
* other improvement: http://forum.soapui.org/viewtopic.php?f=1&t=21467




## Workaround for the SmartBear plugins

**TODO** improve explanation + update pom example

There is no goal in the SmartBear plugins but generation of the war can be done by using the dependency ant the antrun plugins.  
NOTE: We use maven-soapui-plugin as dependency as soapui does not declare transitive dependencies

### Generated directory tree
```
target
  |
  -- soapui
      |
      -- home
          |
          -- bin
          |
          -- lib
      |
      -- generation
```


### Implementation

To see it in a real project, see this [integration test](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/master/src/it/mock-as-war_goal/common-soapui-workaround.xml).  

Content of this integration test:
* export the "mock as war"
* deploy the war in a jetty embedded instance (run with maven)
* run soapui test against the mock
