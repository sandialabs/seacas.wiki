## Developer-Oriented Things (Release, Analyzers, ...)

### Release
   * Current versioning used by SEACAS is the date of the release.  For example, if releasing the code on August 25, 2025, the release version would be `v2025-08-25`
   * When the code is released, it is installed in:
     * Sierra repository for the bjam build
     * Sierra spack updated to pull the latest release
     * External spack so release is available via spack (needed also for internal SRN installs)
     * Trilinos
   * The most efficient order to do this is:
     * Update version number in packages/seacas/libraries/ioss/src/Ioss_Version.h
     * snapshot into Sierra.  Create a MR and let it run all builds and tests.
     * Once the sierra MR finishes correctly, tag the code and do a release on github.
     * Can also snapshot/PR into Trilinos at the same time or after the Sierra snapshot/MR
     * Once Sierra and Trilinos MR and PR are passing, then tag the source and create a release in github.
     * Now create a PR for external spack [seacas package](https://github.com/spack/spack-packages/tree/develop/repos/spack_repo/builtin/packages/seacas)
     * The checksum that you add to the external spack PR should also be added to the Sierra spack build in environments repository and an MR created here.
     * Once the external spack PR is merged, the SRN installs should get triggered to install the latest release.

### Snapshot into Sierra
   * Make sure Sierra repository is clean and up-to-date with remote repository.
   * Create a Merge Request branch in the Sierra repository.  Something like: 
     * `git checkout -b SEACAS-snapshot-2023-11-11`
   * cd to root of Seacas repository.  Make sure repository is clean and up-to-date with github.
   * Do the snapshot.
     * `cmake/tribits/snapshot.py --skip-commit --orig-dir={full_path_to_seacas}/packages/seacas/ --dest-dir={full_path_to_sierra}/seacas/`
   * cd to {full_path_to_sierra}
   * Sierra also has some other restores needed...
     * `git restore seacas/libraries/svdi/vdi_drivers`
     * `git restore seacas/scripts/grope`
     * Some unit testing has switched from `doctest.h` to `Catch2`, but `Catch2` is not a Sierra TPL, so need to revert those changes:
       * `git restore seacas/libraries/ioss/src/doctest.h`
       * `git restore seacas/libraries/ioss/src/utest`
   * The SEACAS build generates the export files needed for windows.  This does not happen in sierra
     * Do a `git status -uno seacas/libraries/ioss/src` and look for any deleted files that end in `_export.h`
       * If you see any, do a `git restore` on those.
       * can also use wildcards: `git restore seacas/libraries/ioss/src/*_export.h seacas/libraries/ioss/src/*/*_export.h`
   * You can now start adding changed files that will be committed in the merge request.
 
### Snapshot into Trilinos
   * Make sure Trilinos repository is clean and up-to-date with remote repository.  See the CONTRIBUTING.md Trilinos document for more details.  You want to start on the `develop` branch; not `master`
   * Create a Merge Request branch in the Trilinos repository.  Something like: 
     * `git checkout -b SEACAS-snapshot-2023-11-11`
   * cd to root of Seacas repository.  Make sure repository is clean and up-to-date with github.
   * Do the snapshot.
     * `cmake/tribits/snapshot.py --skip-commit --orig-dir={full_path_to_seacas}/packages/seacas/ --dest-dir={full_path_to_trilinos}/packages/seacas/`
   * cd to {full_path_to_trilinos}
   * Trilinos has an embedded version of the lib::fmt library, so there are some estores needed...
     * `git restore packages/seacas/libraries/ioss/src/private_copy_fmt`
     * `git restore packages/seacas/libraries/suplib_cpp/fmt`
     * `git restore packages/seacas/libraries/aprepro_lib/fmt`
     * `git restore packages/seacas/libraries/ioss/cmake/Dependencies.cmake` (related to internal vs external lib::fmt)
     * `git restore packages/seacas/libraries/suplib_cpp/cmake/Dependencies.cmake` (related to internal vs external lib::fmt)
     * `git restore packages/seacas/scripts/CMakeLists.txt` (turns off testing of exodus.py and exomerge.py in Trilinos)
   * You can now start adding changed files that will be committed in the merge request.
   * When creating the PR on the Trilinos github site, make sure that the branch is set to `develop`
   * Fill in details in PR template; in particular the teamname.
   * Labels are `PA: Data Services`, `pkg:seacas`
 
### Tagging a release or intermediate state
   * **Update the version** in `packages/seacas/libraries/ioss/src/Ioss_Version.h`
   * Tagging the current state for use as a release -- begin tag with `v`:
     * `git tag -a -m 'Release the current set of new features' v2024-11-04`
   * Push the tag so available in the github repository:
     * `git push origin --tags` or if you are working with a fork of the repository `git push upstream --tags`
   * Make the tag available as a release through github:
     * click on `Tags` near top of source listing on github
     * click on the tag you want to make a release from
     * click on `Create release from tag` 
     * Fill in the information requested and click `Publish release`
   * See https://git-scm.com/book/en/v2/Git-Basics-Tagging for more details.

### Miscellaneous
 * Codespell: `codespell -I codespell-ignore.txt --skip="*.eps,*.pdf,*.png,*.cgns,*.g"`
   * Checks the spelling of comments and variables in the code base.  There will be lots of false positives, primarily with the Fortran variable names.  The `codespell-ignore.txt` file can be used to add frequent false positives to reduce the clutter.
   * I typically ran about every month or two.
 * Coverity: `git checkout coverity; git merge master; git push; git checkout master`
   * Good static analyzer, although like all of them there are some false positives.
   * I typically ran about once every month or two.
 * Changing build of aprepro_lib to use reflex instead of flex: [Use reflex instead of flex in aprepro_lib](https://github.com/SandiaLabs/seacas/wiki/Using-reflex-instead-of-flex-in-aprepro_lib)
   * Not sure if this is beneficial or not or if it will even work.

