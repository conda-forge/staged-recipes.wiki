1. How do I start editing the recipe?

    There are two ways to get started:

    a. If it is a python package you can generate a skeleton as a starting point with 
       `conda skeleton pypi your_package_name`. You do *not* have to use skeleton, and the 
       recipes produced by skeleton will need to be edited.

    b. Look at one of [these examples](https://github.com/conda-forge/staged-recipes/tree/master/recipes) in this repository and modify it as necessary.

    Your final recipe should have no comments and follow the order in the example.

2. How do I find the hash?

3. How do I exclude a platform?

    Use the `skip` key in the `build` section along with a selector:

    ```yaml
    build:
        - skip: true  # [win]
    ```

    A full description of selectors is [in the conda docs](http://conda.pydata.org/docs/building/meta-yaml.html#preprocessing-selectors).

4. What does `numpy x.x` mean?

    If you have a package which links against numpy you need to build and run against the same version of numpy. 
    Putting `numpy x.x` in the build and run requirements ensure that a separate package will be built for each
    version of numpy that conda-forge builds against.

5. What does the `build: 0` entry mean?

    The build number is used when the source code for the package has not changed but you need to make a new
    build. For example, if one of the dependencies of the package was not properly specified the first time
    you build a package, then when you fix the dependency and rebuild the package you should increase the build 
    number.

    When the package version changes you should reset the build number to `0`.

6. Do I have to import all of my unit tests into the recipe's `test` field?

    No, you do not.

7. Do all of my package's dependencies have to be in conda(-forge) already?

    Short answer: yes. Long answer: In principle, as long as your dependencies are in at least one of
    your user's conda channels they will be able to install your package. In practice, that is difficult 
    to manage, and we strive to get all dependencies built in conda-forge.

8. How do I populate the `hash` field?

9. When or why do I need to use `python setup.py install --single-version-externally-managed --record record.txt`?

    These options should be added to setup.py if your project uses setuptools. The goal is to prevent `setuptools` from creating an `egg-info` directory because they do not interact well with conda.