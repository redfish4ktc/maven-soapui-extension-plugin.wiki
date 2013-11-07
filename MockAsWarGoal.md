The ```mock-as-war``` goal does not exist in SmartBear plugins. It is available in maven-soapui-extension-plugin starting from version 4.5.1.5 (see [#4](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/4))

**IMPORTANT NOTE:** this goal is currently in beta. Thanks for trying it and providing feedbacks.
New features and improvements are [already planned](https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues?labels=goal%3A%3Amock-as-war&milestone=&page=1&state=open).

## Usage

["Mock As War or Deploy as War"](http://www.soapui.org/Service-Mocking/deploying-mock-services-as-war-files.html) is a feature that let us run the mock services in a servlet container.  
This can be usefull to
* provide a mock to a 3rd party
* use this mock in a integration/qa environment where the real services is not available. The mock is then deploy in a container as a regular application (no need to use/know Soapui)
* provide the mock services as an executable jar to make the mock easier to run (no soapui installed, no need for a servlet container, only a JRE is needed). TODO show it can be done with [tomcat-maven-plugin](http://tomcat.apache.org/maven-plugin-trunk/executable-war-jar.html)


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



## Goal details

See the [goal page](Goals#wiki-mock-as-war-goal)


## Workaround for the SmartBear plugins

**TODO** improve explanation + update pom example

There is no goal in the plugins but generation of the war can be done by using the dependency ant the antrun plugins.  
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

To see it in a real project, see this [integration test](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/feature-4-add-mockaswar-goal/src/it/mock-as-war_goal/soapui-4.5.1-workaround/pom.xml) (parent pom is [here](https://github.com/redfish4ktc/maven-soapui-extension-plugin/blob/feature-4-add-mockaswar-goal/src/it/mock-as-war_goal/common-soapui-workaround.xml).  
Content:
* export the "mock as war"
* deploy the war in a jetty embedded instance (run with maven)
* run soapui test against the mock


**Example**

```xml
<?xml version="1.0"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <artifactId>soapui-mockaswar</artifactId>
  <packaging>pom</packaging>
  
  <properties>
    <soapui.version>4.5.1</soapui.version>
  
    <soapui.output.dir>${project.basedir}/target/soapui</soapui.output.dir>
    <soapui.home.fake>${soapui.output.dir}/home/bin</soapui.home.fake>
    <soapui.home.lib>${soapui.home.fake}/../lib</soapui.home.lib>
    <soapui.generation.dir>${soapui.output.dir}/generation</soapui.generation.dir>
    <soapui.war.path>${soapui.generation.dir}/${project.build.finalName}.war</soapui.war.path>
  </properties>

  <dependencies>
    <!-- TODO confirm this is needed
    to be sure that it is in the local repository so can be retrieved by depency:copy -->
    <dependency>
      <groupId>eviware</groupId>
      <artifactId>maven-soapui-plugin</artifactId>
      <version>${soapui.version}</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-dependency-plugin</artifactId>
        <executions>
          <execution>
            <id>copy-soapui-libs</id>
            <phase>generate-resources</phase>
            <goals>
              <goal>copy-dependencies</goal>
            </goals>
            <configuration>
              <excludeScope>provided</excludeScope>
              <outputDirectory>${soapui.home.lib}</outputDirectory>
            </configuration>
          </execution>
          <execution>
            <id>copy-soapui-main-jar</id>
            <phase>generate-resources</phase>
            <goals>
              <goal>copy</goal>
            </goals>
            <configuration>
              <artifactItems>
                <artifactItem>
                  <groupId>eviware</groupId>
                  <artifactId>soapui</artifactId>
                  <version>${soapui.version}</version>
                </artifactItem>
              </artifactItems>            
              <outputDirectory>${soapui.home.fake}</outputDirectory>
            </configuration>
          </execution>
        </executions>
      </plugin>      
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-antrun-plugin</artifactId>
        <executions>
          <execution>
            <id>prepare-soapui-home</id>
            <phase>initialize</phase>
            <goals>
              <goal>run</goal>
            </goals>
            <configuration>
              <target>
                <!-- to be sure it works on linux -->
                <mkdir dir="${soapui.home.fake}" />
                <mkdir dir="${soapui.home.lib}" />
                </target>
            </configuration>
          </execution>     
          <execution>
            <id>generate-mock-as-war</id>
            <phase>prepare-package</phase>
            <goals>
              <goal>run</goal>
            </goals>
            <configuration>
              <target>
                <!-- to be sure it works on linux -->
                <mkdir dir="${soapui.home.fake}" />
                <property name="soapui.generation.working.dir" location="${soapui.generation.dir}/work" />
                <!-- soapui 4.0.1 code does not create subdirectories, so do it ourself -->
                <mkdir dir="${soapui.generation.working.dir}" />
              
                <property name="plugin_classpath" refid="maven.plugin.classpath" />
                
                <echo message="Launching mock as war generator" />
                <java failonerror="true" classname="com.eviware.soapui.tools.SoapUIMockAsWarGenerator" fork="true" classpath="${project.basedir}/target/classes;${plugin_classpath}">
                  <!-- if no set, fail on the environment with no graphical device -->
                  <jvmarg value="-Djava.awt.headless=true" />
                  <jvmarg value="-Dsoapui.ext.libraries=${project.basedir}/src/it/soapui/ext" />
                  <jvmarg value="-Dsoapui.scripting.library=${project.basedir}/src/it/soapui/scripts" />
                  <jvmarg value="-Dsoapui.logroot=${project.basedir}/target/soapui/logs/" />
                  <jvmarg value="-Dsoapui.home=${soapui.home.fake}" />
                  <!-- do not add space between option and value, otherwise, there will be an extra leading whitespace
                  which will make the generation fail -->
                  <arg value="-d${soapui.generation.working.dir}" />
                  <arg value="-f${soapui.war.path}" />
                  <arg value="-w true" />
                  <arg value="${project.basedir}/src/it/soapui/my-soapui-project.xml" />
                </java>
              </target>
            </configuration>
          </execution>
        </executions>
        <dependencies>
          <dependency>
            <groupId>org.apache.ant</groupId>
            <artifactId>ant</artifactId>
            <version>1.8.2</version>
          </dependency>
          <dependency>
            <groupId>eviware</groupId>
            <artifactId>maven-soapui-plugin</artifactId>
            <version>${soapui.version}</version>
          </dependency>
        </dependencies>
      </plugin>
    </plugins>
  </build>
</project>
```
