For now, this will need to be done directly on master. Also, some of these things should be automated. Please feel free to improve.

# 1. Set the versions
Change all of the version references in `package.json` and `.travis.yml` to the new version. Make sure to change the paths in the `deploy` section of the `.travis.yml`. 

DAWG uses [semver](https://semver.org/) versioning.

# 2. Tag your release
Add and commit your changes and then tag your release:
```
git tag -a vX.X.X -m "YOUR MESSAGE HERE"
```

# 3. Push your commits and tags
Then, push the commits and tags:
```
git push
git push --tags
```