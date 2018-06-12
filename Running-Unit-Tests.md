Normally our [Jenkins pipeline](http://trinity:8181/blue/organizations/jenkins/Ocean-Data-Map-Project/activity) would automagically run these tests, but if you're in the process of writing new ones it is worth testing them yourself.

The testing scripts are found in the `tests/` directory. They can be invoked by: 
```python
python -m unittest tests/test_*.py
```
Make sure your Python path is set: 
```sh
[[ ":$PATH:" != *":/opt/tools/miniconda3/bin/:"* ]] && PATH="/opt/tools/miniconda3/bin/:${PATH}"
```