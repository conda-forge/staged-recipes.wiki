`npm` bundles all of the dependencies of a package when it install the package, and so javascript packages generally don't need to depend on one another.

Most of the time these packages are fine as `noarch: generic`. In some cases, though, `npm` compiles something, in which case the package needs to be built separately for each platform. The most common compiled dependencies are probably `node-sass` and `fsevents` (which is Mac-only and usually an optional dependency; in that case, you can either decide to keep the package `noarch` without `fsevents`, or make it arch-dependent so that Mac users get `fsevents` installed too).

Check these things when reviewing recipes that package javascript libraries (see [this comment](https://github.com/conda-forge/staged-recipes/pull/4473#issuecomment-346961665) for more details):

+ The `build` section should have this as the script to pull in only the non-dev dependencies: `script: npm install -g --production .`
+ The `build` requirements are simply: 
```
requirements:
  build:
    - nodejs
```
+ If the package installs a command line tool, e.g. gulp, it also needs `nodejs` at runtime (and the command should of course be tested).
+ The test section should check both that the package is installed and verify that no (platform-specific) binaries were included, like this:
```
test:
  requires:
    - nodejs
  commands:
    - npm list -g {{ name }}
    # Check that no native bindings are installed.
    - '[[ -z $(find $PREFIX/lib/node_modules -name binding.gyp) ]]'  # [unix]
```
(The quotes are necessary because otherwise yaml will think the command is an array. The `# [unix]` selector will make the linter complain, though; need to work out something about that....)