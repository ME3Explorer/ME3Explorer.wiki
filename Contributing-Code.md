Contributing code to the ME3Explorer wiki requires you to follow the guidelines outlined in this document. By not following these guidelines development is impeded because branches will come out of sync and work that has been done on certain features may be unaccounted for. Repeated offenses will restrict your ability to contribute.

* You should use your own fork or branch and commit your changes to this. This branch should be based on the bugfix branch.
* Code that is ready for reviewing, but is not yet put into a release, should be pull-requested (through the website, or through command line if you know how to do that) to bugfix. Code should never be directly pushed to master.
* Bugfix should always be a good point to base a new branch off. A new developer should be able to make a clone of bugfix into their own branch and have it work, so that their own work is not impeded.
* When a new release is made, a pull from bugfix to master is done with the new revision number.
* Releases should always have a changelog. Otherwise user's (and developers) won't know what's actually changed. Changes should only be listed since the last release.
* Releases (binary) should have a single top level folder named ME3Explorer. In this folder should be the contents of bin/debug or bin/release. This folder should be zipped (into a .zip file) and named ME3Explorer_[releasetype]_r[revision].zip. Releasetype being named stable, rc, or dev. If these rules are not followed VersionSwitcher will not work.

New versions must have an exact format for the archive. They must be .zip files, with a top level folder named ME3Explorer. Inside of this should be the output of bin/debug or bin/release. If the attached binary is not in this format Version Switcher will not work.