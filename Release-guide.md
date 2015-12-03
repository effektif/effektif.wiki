Every release should have a git tag that starts with a prefix 'v'

Branch names can optionally be used in the process of releasing and they should have the plain version name.  Release branches should be cleaned up afterwards.

First check that you have no uncommitted changes.

#### Create a release branch

    git branch 3.0.0-alphaX
    git checkout 3.0.0-alphaX
    If you want to share the release branch: git push origin 3.0.0-alphaX

#### Remove -SNAPSHOT from the version on the branch 

    mvn versions:set -DgenerateBackupPoms=false -DnewVersion=3.0.0-alphaX
    git commit -am 'Set release version'

#### Create a release tag

Mind the `v` prefix

    git tag v3.0.0-alphaX
    git push origin v3.0.0-alphaX

#### Publish the release on the central repository

This requires public GPG keys.  For now, only Tom has them set up.

    mvn -Prelease clean deploy

http://central.sonatype.org/pages/working-with-pgp-signatures.html
http://central.sonatype.org/pages/apache-maven.html


#### Publish the release on GitHub

https://github.com/effektif/effektif/releases/new

* _Tag version_ and _Release title_ are both the release tag, e.g. `v3.0.0-alphaX`
* Add release notes
* Check the _This is a pre-release_ option

#### Announce the release on Twitter and in the Gitter chat room

Effektif open-source release v3.0.0-alpha2: simplified workflow engine API https://github.com/effektif/effektif/releases/tag/v3.0.0-alpha2

#### Delete the release branch

    git branch -d 3.0.0-alphaX
    git push origin :3.0.0-alphaX

#### Increase version on master 

    mvn versions:set -DnewVersion=3.0.0-alphaY-SNAPSHOT -DgenerateBackupPoms=false
    git commit -am 'Set snapshot version'

#### Update documentation

Update the Maven dependency on the [[Maven dependency and API cheatsheet]] page and in the [[Tutorial]].