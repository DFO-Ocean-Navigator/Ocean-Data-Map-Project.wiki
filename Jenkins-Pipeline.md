## Intro
Our [Jenkins pipeline](http://trinity:8181/blue/organizations/jenkins/Ocean-Data-Map-Project/activity) will detect commit changes in all branches and pull requests that have a Jenkinsfile defined. It will run the following steps:
1. Clone this repository and checkout the current branch.
2. Download and build the Javascript frontend.
3. Run any Python unit tests that are placed in the pipeline script.

## Adding a new test
* To add a new test, make sure it's in the `tests/` repository folder and it's runnable via:
    ```python
    python -m unittest tests/test_myTest.py
    ```
    See [https://github.com/DFO-Ocean-Navigator/Ocean-Data-Map-Project/wiki/Running-Unit-Tests](https://github.com/DFO-Ocean-Navigator/Ocean-Data-Map-Project/wiki/Running-Unit-Tests) for more info on running the tests manually.
