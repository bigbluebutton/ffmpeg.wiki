## Prerequisites

* Ubuntu 18.04 system with package building tools installed: `git-buildpackage`
* Checkout of this repository, made with the command: `gbp clone git@github.com:bigbluebutton/ffmpeg.git`

## Importing a new Ubuntu package revision (preferred)

The packaging in this repository is currently based on Ubuntu Focal: https://packages.ubuntu.com/focal/ffmpeg
From the Ubuntu page, download all of the files listed under "Download Source Package ffmpeg" to the parent directory of your checkout of this repository.

Change into the repository, and ensure that you have the `master` branch checked out

Run `gbp import-dsc ../ffmpeg_X.X.X-XXXX.dsc` to import the new ubuntu package version

## Importing a new upstream package revision (for faster minor version updates)

Download the ffmpeg release tarball from https://www.ffmpeg.org/download.html and save it to the parent directory of your checkout of this repository.

Change into the repository, and ensure that you have the `master` branch checked out

Run `gbp import-orig --upstream-branch=upstream --debian-branch=master ../ffmpeg-X.X.X.tar.bz2` to import the new upstream package version. It will prompt you to confirm that it parsed the version number correctly.

Run `gpb dch --debian-branch=master -N 7:X.X.X-1bbb1 -D bionic` to add the new version information to the changelog, and commit the changelog file.

## Merging a new package version into the BigBlueButton branch

The `bigbluebutton` branch is where the customizations of the ffmpeg package for the BigBlueButton environment live.

Run `git checkout bigbluebutton` then `git merge master`
Edit the file `debian/changelog` and ensure the current version number is correct. Append `bbb1` if it's not already present. The distribution should be the newest Ubuntu version we support, currently `bionic`.

Commit the merge and updated changelog.