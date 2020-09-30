## Prerequisites

* Ubuntu 18.04 system with package building tools installed: `git-buildpackage`
* Checkout of this repository, made with the command: `gbp clone --all --upstream-branch=upstream --debian-branch=master git@github.com:bigbluebutton/ffmpeg.git`

## Importing a new Ubuntu package revision (preferred)

The packaging in this repository is currently based on Ubuntu Focal: https://packages.ubuntu.com/focal/ffmpeg
From the Ubuntu page, download all of the files listed under "Download Source Package ffmpeg" to the parent directory of your checkout of this repository.

Change into the repository, and ensure that you have the `master` branch checked out

Run `gbp import-dsc --upstream-branch=upstream --debian-branch=master --pristine-tar ../ffmpeg_X.X.X-XXXX.dsc` to import the new ubuntu package version

## Importing a new upstream package revision (for faster minor version updates)

Download the ffmpeg release tarball from https://www.ffmpeg.org/download.html and save it to the parent directory of your checkout of this repository.

Change into the repository, and ensure that you have the `master` branch checked out

Run `gbp import-orig --upstream-branch=upstream --debian-branch=master --pristine-tar ../ffmpeg-X.X.X.tar.bz2` to import the new upstream package version. It will prompt you to confirm that it parsed the version number correctly.

Run `gpb dch --debian-branch=master -N 7:X.X.X-1bbb1 -D bionic` to add the new version information to the changelog, and commit the changelog file.

## Merging a new package version into the BigBlueButton branch

The `bigbluebutton` branch is where the customizations of the ffmpeg package for the BigBlueButton environment live.

Run `git checkout bigbluebutton` then `git merge master`
Edit the file `debian/changelog` and ensure the current version number is correct. Append `bbb1` if it's not already present. The distribution should be the newest Ubuntu version we support, currently `bionic`.

Commit the merge and updated changelog.

Use `git push --all` to push all tracking branches.

## Prepare a release for Ubuntu 18.04 (bionic)

Checkout the `bionic` branch, and run `git merge bigbluebutton`.
Edit the `debian/changelog` file to add `~ubuntu18.04` to the end of the version number, and make sure the distribution field says `bionic`, and commit the merge (resolving any other conflicts as appropriate)

You can use `gbp buildpackage --git-pbuilder --git-dist=bionic` to do a test package build (this will create a lot of package files in the parent directory of the git repo!). You may need to run `git reset --hard ; git clean -dxf` to remove some generated files afterwards.

To prepare the ppa upload, run `gbp buildpackage --git-tag -d -S` in the git repository. You may need to run `git reset --hard ; git clean -dxf` to remove some generated files afterwards. It will generate a `source.changes` file in the parent directory.

Change to the parent directory, then run `dput ppa:bigbluebutton/support ffmpeg_VVV_source.changes`

Run `git push --all --follow-tags` to push the changes back to github.

## Prepare a release for Ubuntu 16.04 (xenial)

Checkout the `xenial` branch, and run `git merge bigbluebutton`.
Edit the `debian/changelog` file to add `~ubuntu16.04` to the end of the version number, and make sure the distribution field says `xenial` and commit the merge (resolving any other conflicts as appropriate)

You can use `gbp buildpackage --git-pbuilder --git-dist=xenial` to do a test package build (this will create a lot of package files in the parent directory of the git repo!). You may need to run `git reset --hard ; git clean -dxf` to remove some generated files afterwards.

To prepare the ppa upload, run `gbp buildpackage --git-tag -d -S` in the git repository. You may need to run `git reset --hard ; git clean -dxf` to remove some generated files afterwards. It will generate a `source.changes` file in the parent directory.

Change to the parent directory, then run `dput ppa:bigbluebutton/support ffmpeg_VVV_source.changes`

Run `git push --all --follow-tags` to push the changes back to github.