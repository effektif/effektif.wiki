This page explains how to publish a release to https://oss.sonatype.org/#nexus-search;quick~effektif

Every release should have a git tag that starts with a prefix 'v'

Branch names can optionally be used in the process of releasing and they should have the plain version name.  Release branches should be cleaned up afterwards.

First check that you have no uncommitted changes.

#### Create a release branch

    git checkout -b 3.0.0-betaX
    If you want to share the release branch: git push origin 3.0.0-betaX

#### Remove -SNAPSHOT from the version on the branch 

    mvn versions:set -DgenerateBackupPoms=false -DnewVersion=3.0.0-betaX
    git commit -am 'Set version to 3.0.0-betaX'

#### Create a release tag

Mind the `v` prefix

    git tag v3.0.0-betaX
    git push origin v3.0.0-betaX

#### Publish the release on the central repository

This requires public GPG keys.  For now, only Tom has them set up.

    mvn -Prelease clean deploy

http://central.sonatype.org/pages/working-with-pgp-signatures.html
http://central.sonatype.org/pages/apache-maven.html


#### Publish the release on GitHub

https://github.com/effektif/effektif/releases/new

* _Tag version_ and _Release title_ are both the release tag, e.g. `v3.0.0-betaX`
* Add release notes
* Check the _This is a pre-release_ option

#### Announce the release on Twitter and in the Gitter chat room

Effektif open-source release v3.0.0-alpha2: simplified workflow engine API https://github.com/effektif/effektif/releases/tag/v3.0.0-betaX

#### Delete the release branch

    git branch -d 3.0.0-betaX
    git push origin :3.0.0-betaX

#### Increase version on master 

    git checkout master
    mvn versions:set -DgenerateBackupPoms=false -DnewVersion=3.0.0-betaX-SNAPSHOT
    git commit -am 'Set snapshot version'

#### Update documentation

Update the Maven dependency on the [[Maven dependency and API cheatsheet]] page and in the [[Tutorial]].