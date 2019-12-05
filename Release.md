# Instructions

1. Ensure the [version string in setup.py](https://github.com/cytomining/cytominer-database/blob/master/setup.py#L6) is up to date. See [PEP 440](https://www.python.org/dev/peps/pep-0440/) for version string formatting.
2. Ensure that requirements.txt is updated. readthedocs is configured to use this as the requirements file (this needs to be set in the [advanced settings of readthedocs](https://readthedocs.org/dashboard/cytominer-database/advanced/)).
3. Ensure that the [web hook for readthedocs](https://github.com/cytomining/cytominer-database/settings/hooks/16432057) is configured to activate on release events. (Note: push events were enabled, but this was activating a build of the documentation on every push to the repository.)
4. [Draft a new release](https://github.com/cytomining/cytominer-database/releases/new). If `VERSION` is the setup.py version string, then:
    * the "Tag version" should be `vVERSION`
    * the "Release title" should be `VERSION`
  
    Briefly describe the release. Note any new features or backward incompatible changes. It's nice to cite the efforts of community contributors here, too.

5. Click "Publish release".

# Post-release

## PyPI

1. Update the PyPI cytominer-database package to new release version by following [these steps](https://packaging.python.org/tutorials/packaging-projects/).
1. When installing the package from test.pypi.org use `pip install cytominer-database==<VERSION> --extra-index-url=https://test.pypi.org/simple/`. The instructions on Test PyPi to install are [wrong](https://stackoverflow.com/a/57152360).
1. Ensure the [package is on PyPI](https://pypi.python.org/pypi/cytominer-database).
1. Ensure the [documentation is updated](http://cytominer-database.readthedocs.io/en/latest/), you may need an administrator to [activate the built version](https://readthedocs.org/projects/cytominer-database/versions/). You can [check the status of a build](https://readthedocs.org/projects/cytominer-database/builds/), too.

## Conda-Forge

We also support conda package management on [conda-forge](https://conda-forge.org/).

1. The cytominer-database conda package is maintained on an auto-generated [feedstock](https://github.com/conda-forge/cytominer_database-feedstock).
2. To update the cytominer-database feedstock for a new release version, follow the steps outlined in the [conda-forge community guidelines](https://conda-forge.org/#update_recipe).