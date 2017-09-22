# Installation

## Requirements
* [Python 2.7 or 3.6](https://www.python.org/downloads/)
* [Git](https://git-scm.com/download/)

## Pip
1. Fork the [cytominer-database repository](https://github.com/cytomining/cytominer-database/)
1. Install the project and its dependencies:
    ```
    git clone git@github.com:USERNAME/cytominer-database.git
    cd cytominer-database
    pip install --upgrade --editable .
    ```

# Tests

## Pip
1. Install the project and test dependencies:
    ```
    pip install --upgrade --editable .[test]
    ```
1. Run the tests:
    ```
    pytest
    ```
    or an individual test:
    ```
    pytest tests/TEST_FILENAME.py
    ```

# Documentation

## Pip
1. Install the project and documentation dependencies:
    ```
    pip install --upgrade --editable .[doc]
    ```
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