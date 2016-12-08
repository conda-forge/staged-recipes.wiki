First make sure you have both `defaults` and `conda-forge` channels in your `.condarc`. (Other custom channels may affect the re-rendering, this is being addressed in https://github.com/conda-forge/conda-smithy/issues/387)

```shell
conda config --add channels defaults --force
conda config --add channels conda-forge --force
```

then install `conda-smithy` in your root environment

```shell
conda install -c conda-forge conda-smithy
```

now, from the root directory of the feedstock, type:

```shell
conda smithy rerender
```

and commit the changes!

Note that there is a bot that issue the re-rendering periodically.
We need to re-render only when we want to force it or when there is a strike and the negotiations with
the bots union is not going anywhere.

PS: We need to re-render when changing:

- the `yum_requirements.txt`;
- the platform config (`skip` sections);
- build issues that are due to a feedstock config update.
