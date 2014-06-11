**NOTE: DOCUMENTATION IN PROGRESS**

Almost all Smartbear SoapUI maven plugin artifacts have dependencies issues (mainly missing dependencies). Generally this is fixed in maven-soapui-extension-plugin

## Dependency issues in SoapUI versions

This page tries to summarize missing dependencies by version.

* 3.6.1
  * https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/37
* 4.0.0
  * Issue 7 https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/7
* 4.0.1
  * SmartBear pro plugin cannot be used at all (see [Releases-4.0.1.x](../Releases-4.0.1.x))
* 4.5.0
  * OSS only: Issue 65 https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/65 (we should add an integration test showing the issue and closing the issue)
* 4.5.1
  * OSS and PRO: https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/62
* Issue #85 https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/85#issuecomment-39042946
  * 4.5.0 to 4.6.0: add the 2 missing dependencies
  * 4.6.1 to 4.6.4: add only jgoodies forms dependency
* 5.0.0-beta
  * missing license4j, see https://github.com/redfish4ktc/maven-soapui-extension-plugin/issues/109


All known versions
* jasperreports coordinates in the soapui repo does not match coordinates of the pom stores in the jar (prevent Artifactory mirroring), see #67


## SoapUI Java FX dependency

Soapui 5.0.0-beta introduces dependency to javaFX but this dependency
* is declared or not regarding of the java version
* has a system scope and path to jar is in the java.home

As a result, it is not possible to run the plugin out of the box with Sun/Oracle JDK 6, Open JDK 6 and 7 because JavaFX is not installed along with these jdk

in progress: find and document a workaround (see #125)

Drawback: internal browser is automatically disabled and a warning is logged
`[main] WARN  com.eviware.soapui.SoapUI - Could not find jfxrt.jar. Internal browser will be disabled.`