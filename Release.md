# Instructions

1. Ensure the [version string in setup.py](https://github.com/cytomining/cytominer-database/blob/master/setup.py#L6) is up to date. See [PEP 440](https://www.python.org/dev/peps/pep-0440/) for version string formatting.
1. Ensure that requirements_doc.txt is updated. readthedocs is configured to use this as the requirements file (this needs to be set in the [advanced settings of readthedocs](https://readthedocs.org/dashboard/cytominer-database/advanced/)
1. Ensure that the [web hook](https://github.com/cytomining/cytominer-database/settings/hooks/16432057) for readthedocs is configured 
1. [Draft a new release](https://github.com/cytomining/cytominer-database/releases/new). If `VERSION` is the setup.py version string, then:
    * the "Tag version" should be `vVERSION`
    * the "Release title" should be `VERSION`
  
    Briefly describe the release. Note any new features or backward incompatible changes. It's nice to cite the efforts of community contributors here, too.
1. Click "Publish release".

# Post-release
1. Ensure the [package is on PyPI](https://pypi.python.org/pypi/cytominer-database)
1. Ensure the [documentation is updated](http://cytominer-database.readthedocs.io)