1. Edit setup.py to bump the version number
2. `$ git tag -a v1.0.3 -m 'v1.0.3 release'`
3. `$ git push origin --tags`
4. `$ python setup.py sdist register upload`