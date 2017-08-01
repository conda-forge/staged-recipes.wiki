Namespace packages can cause trouble with conda.  One of conda's key assumptions is that installation is simply unpacking an archive file.  This greatly simplifies the install process, but does not allow for registration schemes, where plugins or add-ons are registered in a single file.  Conda can't edit files, only replace them.

For namespace packages, which have the general structure:

- group
    - group.feature1
    - group.feature2

we must finesse things with conda packages.  The recommend structure is:

1. Group package, which establishes the 'group' folder name
    - contains an empty ``__init__.py`` file in that 'group' folder
2. any other packages install into that folder, but you must take care to *never* replace ``__init__.py`` with any more complicated functionality.