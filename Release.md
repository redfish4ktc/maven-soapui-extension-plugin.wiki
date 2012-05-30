We use the maven-release-plugin to release the project and follow https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide


## Maven version

Even if the build supports previous maven versions, use maven 3 to perform the release.


## What to do
Follow the procedure: 
* execute 'mvn release:prepare release:perform' 
* [promote](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8.ReleaseIt) the artifact from staging in Sonatype repository (TODO: add info about the use of the plugin, see nexus ref guide)
* all git operations have been made locally, so we need to push them by executing (at least) 'git push && git push --tags'


## Release tips

### testing configuration for the release

expecially to check gpg configuration and generate gpg signatures
do a dry run
use the profile release from Sonatype: 'mvn clean verify -Psonatype-oss-release'


### batch-mode (-B or --batch-mode option)

if a passphrase is configured for the gpg key, there are to choices
* do not used the batch-mode and set the passphrase when maven ask for it
* add an option to the cli. Example: mvn release:perform -Darguments=-Dgpg.passphrase=<<PASSPHRASE>>


### gpg client on windows

Instead of installing a client to get a gpg.exe executable for the release, configure gpg via "git bash" and make the maven release with "git bash".


