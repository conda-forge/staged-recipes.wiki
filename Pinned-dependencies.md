In order to maintain a freely installable collection of built distributions, we currently attempt to provide builds against the following dependency versions:

```
          'jpeg': 'jpeg 9*',
          'libtiff': 'libtiff 4*',
          'xz': 'xz 5.0.*',  # To be changed once we have the Python recipe.
          'libnetcdf': 'libnetcdf 4.3*',
          'hdf5': 'hdf5 1.8.15*',
          'tk': 'tk 8.5*',
          'zlib': 'zlib 1.2*',
          'readline': 'readline 6.2*',
          'openssl': 'openssl 1.0.2g',
          'libtiff': 'libtiff 4.0.*',  # FIXME: Maybe we should drop this. The real issue is the jpeg and xz used to build libtiff.
          'freetype': 'freetype 2.5.*',
          'libpng': 'libpng 1.6*',
```