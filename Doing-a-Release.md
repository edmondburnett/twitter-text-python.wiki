1. Merge any changes from the `develop` branch into `master`
2. Edit setup.py to bump the version number
3. Edit ttp.py to bump the __version__ number
4. `$ git tag -a v1.0.3 -m 'v1.0.3 release'`
5. `$ git push origin --tags`
6. `$ python setup.py sdist register upload`