For now, this will need to be done directly on master. Also, some of these things should be automated. Please feel free to improve.

### Prerequisites
DAWG uses [semver](https://semver.org/) versioning. Here is how this applies:
- patch: Fixing an issue without changing functionality.
- minor: Adding functionality.
- major: Removing functionality.

### 1. Set the versions
Use the [npm-version](https://docs.npmjs.com/cli/version) command to bump the version in your `package.json`, make a commit with the new version number and a new tag (again with the same version number):
```
npm version (patch|minor|major)
```

### 2. Push your commits and tags
Then, push the commits and tags:
```
git push
git push --tags
```

# Inspiration
https://hackernoon.com/a-branching-and-releasing-strategy-that-fits-github-flow-be1b6c48eca2

# Other Info
Change all of the version references in `package.json` and `.travis.yml` to the new version. Make sure to change the paths in the `deploy` section of the `.travis.yml`. Add and commit your changes and then tag your release:
```
git tag -a vX.X.X -m "YOUR MESSAGE HERE"
```

Then, push the commits and tags:
```
git push
git push --tags
```

*For now, this will need to be done directly on master (I think).*

# Tracis CI
We use TravisCI for continuous integration and delivery. More specifically, it builds and stores artifacts to GitHub release section.

### Current Travis Configuration File

[dawg/vusic](https://github.com/dawg/vusic/blob/master/.travis.yml)

### GitHub Releases Uploading

[Travis CI Documentation](https://docs.travis-ci.com/user/deployment/releases/)