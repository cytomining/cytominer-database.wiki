# Instructions

1. Ensure the [version string in setup.py](https://github.com/cytomining/cytominer-database/blob/master/setup.py#L6) is up to date. See [PEP 440](https://www.python.org/dev/peps/pep-0440/) for version string formatting.
2. Ensure that the [version string in setup.cfg](https://github.com/cytomining/cytominer-database/blob/master/setup.cfg#L13) matches. This line ensures that online documentation points to the correct package version. Updating these values will overwrite their assignment in `doc/conf.py`.
3. Ensure that the copyright and authors are updated in [`doc/conf.py`](https://github.com/cytomining/cytominer-database/blob/master/doc/conf.py#L51-L52). Note that you can test the build with `python setup.py build_sphinx --build-dir doc/_build`.
4. Ensure that requirements.txt is updated. readthedocs is configured to use this as the requirements file (this needs to be set in the [advanced settings of readthedocs](https://readthedocs.org/dashboard/cytominer-database/advanced/)).
5. Ensure that the [web hook for readthedocs](https://github.com/cytomining/cytominer-database/settings/hooks/16432057) is configured to activate on release events.
6. [Draft a new release](https://github.com/cytomining/cytominer-database/releases/new). If `VERSION` is the setup.py version string, then:
    * the "Tag version" should be `vVERSION`
    * the "Release title" should be `VERSION`
  
    Briefly describe the release. Note any new features or backward incompatible changes. It's nice to cite the efforts of community contributors here, too.

7. Click "Publish release".

# Post-release

## PyPI

1. Update the PyPI cytominer-database package to new release version by following [these steps](https://packaging.python.org/tutorials/packaging-projects/#generating-distribution-archives) but **with one exception**.
    * Run `python setup.py sdist bdist_wheel build_sphinx --build-dir doc/_build`
2. When installing the package from test.pypi.org use `pip install cytominer-database==<VERSION> --extra-index-url=https://test.pypi.org/simple/`. The instructions on Test PyPi to install are [wrong](https://stackoverflow.com/a/57152360).
3. Ensure the [package is on PyPI](https://pypi.python.org/pypi/cytominer-database).

## Conda-Forge

We also support conda package management on [conda-forge](https://conda-forge.org/).

1. The cytominer-database conda package is maintained on an auto-generated [feedstock](https://github.com/conda-forge/cytominer_database-feedstock).
2. To update the cytominer-database feedstock for a new release version, follow the steps outlined in the [conda-forge community guidelines](https://conda-forge.org/#update_recipe).

## Read The Docs

Our documentation is built automatically using [sphinx](http://www.sphinx-doc.org/en/master/).

1. Ensure the [documentation is updated](http://cytominer-database.readthedocs.io/en/latest/), you may need an administrator to [activate the built version](https://readthedocs.org/projects/cytominer-database/versions/).
