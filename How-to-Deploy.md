We currently use [GitHub Actions](https://github.com/features/actions) to automate the deployment process. Whenever a tag is pushed to GitHub, a new release is drafted, the application is built on Windows, MacOS and Linux, and the files are uploaded to the assets section of the release.

See [the current workflow file](https://github.com/dawg/vusic/blob/master/.github/workflows/build.yml) that automates this process 📁

## Prerequisites
DAWG uses [semver](https://semver.org/) versioning. Here is how this applies:
- patch: Fixing an issue without changing functionality.
- minor: Adding functionality.
- major: Removing functionality.

## Steps
### 1. Set the new version
Use the [npm-version](https://docs.npmjs.com/cli/version) command to bump the version in your `package.json`, make a commit with the new version number and a new tag (again with the same version number). Make sure to use the appropriate version type:
```
npm version (patch|minor|major)
```

For more information on how to choose the correct semver version to update, see the [development lifecycle section](./development-lifecycle) of the Wiki.

### 2. Push your commits and tags
Then, push the commits and tags:
```
git push
git push --tags
```

## FAQ
### Do we have changelogs?
Not yet, but they will be relatively simple to add to this process.
