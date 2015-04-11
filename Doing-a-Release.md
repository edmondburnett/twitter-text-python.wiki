1. Merge any changes from the `develop` branch into `master`
2. Edit README.md to update changelog and relevant documentation
3. Edit setup.py to bump the version number
4. Edit ttp.py to bump the __version__ number
5. `$ git tag -a v1.0.3 -m 'v1.0.3 release'`
6. `$ git push origin --tags`
7. `$ python setup.py sdist register upload`