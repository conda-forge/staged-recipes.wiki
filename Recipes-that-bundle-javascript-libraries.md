`npm` bundles all of the dependencies of a package when it install the package. Most of the time these packages are fine as `noarch` but in some cases `npm` compiles something, in which case the package needs to be built separately for each platform.

Check these things when reviewing recipes that package javascript libraries (see [this comment](https://github.com/conda-forge/staged-recipes/pull/4473#issuecomment-346961665) for more details):

+ The `build` section should have this as the script to pull in only the non-dev dependencies: `script: npm install -g --production .`
+ The `build` requirements are simply: 
```
requirements:
  build:
    - nodejs
```
+ If the package installs a command line tool, e.g. gulp, it also needs `nodejs` at runtime.
+ The test section should check both that the package is installed and look for binaries, like this:
```
est:
  requires:
    - nodejs
  commands:
    - npm list -g {{ name }}
    # Check that no native bindings are installed.
    - [[ -z $(find $PREFIX/lib/node_modules -name binding.gyp) ]]  # [unix]
```