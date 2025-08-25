## Developer-Oriented Things (Release, Analyzers, ...)
 * Codespell: `codespell -I codespell-ignore.txt --skip="*.eps,*.pdf,*.png,*.cgns,*.g"`
 * Coverity: `git checkout coverity; git merge master; git push; git checkout master`
 * Changing build of aprepro_lib to use reflex instead of flex: [Use reflex instead of flex in aprepro_lib](https://github.com/SandiaLabs/seacas/wiki/Using-reflex-instead-of-flex-in-aprepro_lib)
### Snapshot into Sierra:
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
 
### Tagging a release or intermediate state
   * **Update the version** in `packages/seacas/libraries/ioss/src/Ioss_Version.h`
   * Just need a tag so a specific change can be pulled into Sierra -- begin tag with `i`:
     * `git tag -a -m 'Intermediate tag so Sierra can use Special PR merge' i2024-11-04`
     * NOTE: intermediate releases can't be used in external spack.  Use release details below.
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

