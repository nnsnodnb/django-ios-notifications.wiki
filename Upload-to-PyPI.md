```bash
$ python setup.py sdist bdist_wheel --universal
$ pip install twine
$ twine register dist/ios-notification-0.0.x.tar.gz
$ twine register dist/ios_notification-0.0.x-py2.py3-none-any.whl
$ twine upload dist/*
```