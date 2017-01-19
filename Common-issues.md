### I need files in source directory for testing. How do I access them?

Use the [`test/source_files`](http://conda.pydata.org/docs/building/meta-yaml.html#source-files) option to copy the files to the testing stage:

```yaml
test:
  source_files:
    - test-data.txt
    - some/directory
    - some/directory/pattern*.sh
```

### Why is staged-recipes building my package 3 times when python is only a build dependency

Because in staged-recipes we build every possible combination of Python and NumPy that is supported by the recipe. However, we can't know which ones will be needed in advance so we use one build to do the whole job. Once this is converted to a feedstock that won't be necessary any more as each version will be a separate item in a build matrix (with the exception of Circle CI).

### Python 2.7 x64 tests on Windows fails when using CMake's Visual Studio generator

This is an appveyor issue. https://github.com/conda/conda-build/issues/1327. Try `NMake Generator` and if that doesn't work, create an issue.

### Can I use a newer MSVC compiler for compiling a Python 2.7 extension?

From numpy wiki, the standard instructions are to compile extensions with the same version of MSVS used to compile Python itself - MSVS 2008 for Python 2.7, MSVS 2010 for Python 3.3 and 3.4, MSVS 2015 for Python 3.5. If you try to compile extensions with different MSVS versions you may well run into clashes between the run-time libraries used by the different MSVS versions.

### Why do I need python for compiling a C/C++ library in Windows?

Since the C/C++ library is dependent on the MSVC runtime it has been compiled with, you need to compile and link against different MSVC versions. Conda-forge's logic doesn't let you compile it for different MSVC versions, but adding Python as a build-time dependency would create 3 jobs for each python version and hence 3 MSVC versions. See https://github.com/conda-forge/staged-recipes/wiki/VC-features. 

If you really want to avoid python, need to compile against only one MSVC runtime (MSVC 2015) and you are feeling adventurous, see https://github.com/conda-forge/re2-feedstock for an example.