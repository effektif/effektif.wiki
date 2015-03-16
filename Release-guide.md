Every release should have a git tag that starts with a prefix 'v'

Branch names can optionally be used in the process of releasing and they should have the plain version name.  Release branches should be cleaned up afterwards.

#### Create a release branch

```
git branch -d 3.0.0-alpha1
git push origin 3.0.0-alpha1
```

#### Update the maven version number on the branch 

mvn versions:set -DnewVersion=3.0.0-alpha1 -DgenerateBackupPoms=false

#### Create a release tag

Mind the `v` prefix

```
git branch -d v3.0.0-alpha1
git push origin v3.0.0-alpha1
```

#### Publish the release on the central repository

This requires public GPG keys.  For now, only Tom has them set up.
```
mvn -Prelease clean depoy
```

#### Publish the release on github

https://github.com/effektif/effektif/releases

#### Tweet

#### Delete a release branch

```
git branch -d 3.0.0-alpha1
git push origin :3.0.0-alpha1
```
