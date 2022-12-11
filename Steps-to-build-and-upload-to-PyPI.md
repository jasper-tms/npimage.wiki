This page contains the (very standard) commands I run to build this package and upload it to PyPI.

After committing any code changes, update the version number in `setup.py` according to the [semver.org](https://semver.org) guidelines and commit that change. Then:
```
# Activate an environment has updated versions of `build` and `twine`
workon pypi
pip install --upgrade build twine

python setup.py sdist bdist_wheel
twine upload -r testpypi dist/*
```
Then make a virtualenv to test the upload
```
mkvirtualenv test-npimage
# Install requirements from standard PyPI
pip install -r requirements.txt
# Install npimage from test PyPI
pip install -i https://test.pypi.org/simple/ numpyimage
```
and test the changes to `npimage`
```python
import npimage
blah = npimage.do_something()
```
After verifying the new package looks good, upload it to standard PyPI
```
twine upload dist/*
```
Finally, mark the release on Github through [New release](https://github.com/jasper-tms/npimage/releases/new)