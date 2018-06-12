The testing scripts are found in the `tests/` directory. They can be invoked by: 
```python
python -m unittest tests/test_*.py
```
Make sure your Python path is set: 
```sh
[[ ":$PATH:" != *":/opt/tools/miniconda3/bin/:"* ]] && PATH="/opt/tools/miniconda3/bin/:${PATH}"
```