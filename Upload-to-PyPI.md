```bash
$ python setup.py sdist bdist_wheel --universal
$ pip install twine
$ twine upload dist/*
```