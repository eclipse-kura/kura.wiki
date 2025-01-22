# Introduction

Kura has always used the [GitFlow branching model](http://nvie.com/posts/a-successful-git-branching-model/).
While this model seems reasonable on the paper, in practice it is cumbersome, error-prone and ...
The flaws of the GitFlow branching model are addressed in [this anti-GitFlow article](http://endoflineblog.com/gitflow-considered-harmful) and its [follow-up](http://endoflineblog.com/follow-up-to-gitflow-considered-harmful).
The article proposes a simplified Git workflow which differs from the GitFlow model only on two fundamental aspects:

1. There is only one eternal branch (in our case the _develop_ branch). All the development is made on the _develop_ branch
2. Artifacts are released from the head of the _release_ branch and the release tag is applied to the head of the _release_ branch

# Kura QA and Release Using the GitFlow Model

The GitFlow model describes the release process as:

1. Create a _release_ branch off the _develop_ branch
2. Start QA and fix bugs on the _release_ branch
3. Merge the _release_ branch on the _master_ branch
4. Tag the _master_ branch
5. Merge the _release_ branch on the _develop_ branch
6. Delete the _release_ branch

This flow is cumbersome due to the need of merging the _release_ branch both on the _master_ and _develop_ branches.
It also contains a flaw. The released artifacts should be built from the release tag (4) but there is an implicit assumption that the merge of _release_ branch on _master_  (3) will not cause any conflict.

Having conflicts (and they happened in the past) has the potential to invalidate the last QA iteration.

This last consideration alone is enough to look for a better Git workflow

# Kura QA and Release Using the Anti-GitFlow Model

The anti-GitFlow model drops the _develop_ branch and describes the release process as:

1. Create a _release_ branch off the _master_ branch
2. Start QA and fix bugs on the _release_ branch
3. Tag the _release_ branch
4. Merge the _release_ branch on the _master_ branch
5. Delete the _release_ branch

This workflow corrects all the GitFlow defects.
When we are done with the QA (2), the release candidate artifacts (jars, installers, etc) are available from the latest CI build of the _release_ branch. We just need to tag (3) the head of the _release_ branch and publish/deploy the artifacts. The release is formally done.

Merging the _release_ branch on the _master_ branch (4) can be considered a finalization or post-release step.
Conflicts occurring in this step will be addressed as part of the next development cycle.

Also note that deleting the _release_ branch (5) does not delete the release tag.

Compared with the GitFlow model, there is one less merge and a better confidence that the released artifacts
are the same binaries that have been validated by the QA process.

# Continuous Integration
To support the new workflow we need a minimum of three jobs:

1. _kura-master_ providing snapshot builds
2. _kura-release-candidate_ providing release candidate builds for QA from the current _release_ branch
3. _kura-release_ deploying the artifacts from the last release candidate build

On Eclipse Hudson the _kura-release_ job can use the [Clone Workspace SCM Plugin](http://wiki.hudson-ci.org/display/HUDSON/Clone+Workspace+SCM+Plugin) to only publish/deploy the release candidate artifacts of the last _kura-release-candidate_ build 

# Differences with the Anti-GitFlow Model
To guarantee the most stable experience for our users, the Kura development team decided to deviate from the anti-Gitflow model in one fundamental way: the _release_ branch **won't be merged** on the _develop_ branch at the end of the release process and continue to live as a "maintenance" branch. This allows us to keep working on the _develop_ branch and, in case the need might arise, backport changes to the _release_ branches allowing for a streamlined release process for hotfixes and patches. 

As a result the Kura Gitflow model will have multiple "eternal" branches: the _develop_ branch and the _release_ (i.e maintenance) branches.