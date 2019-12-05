# Installation

## Requirements
* [Python 2.7 or 3.5/3.6](https://www.python.org/downloads/)
* [Git](https://git-scm.com/download/)

## Pip
1. Fork the [cytominer-database repository](https://github.com/cytomining/cytominer-database/)
1. Install the project and its dependencies:
    ```
    git clone git@github.com:USERNAME/cytominer-database.git
    cd cytominer-database
    pip install --upgrade -r requirements.txt
    ```

# Tests

## Pip
1. Run the tests:
    ```
    pytest
    ```
    or an individual test, e.g.:
    ```
    pytest tests/test_ingest.py
    ```
    or an individual module, e.g.:
    ```
    pytest tests/test_ingest.py::test_seed
    ```
    or an individual fixture within a module, e.g.:
    ```
    pytest tests/test_ingest.py::test_seed[htqc]
    ```

# Documentation

## Pip
1. Build the HTML documentation (Linux/OS X):
    ```
    cd doc
    make html
    ```
    Build the HTML documentation (Windows):
    ```
    cd doc
    .\make.bat html
    ```