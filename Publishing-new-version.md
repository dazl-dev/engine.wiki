In order to publish new version of packages you have to do following:
- switch to `master` branch
- pull latest changes
- run following command in terminal from the root folder:
```
yarn lerna version [patch|minor|major]
```

> NOTE: you will need a permissions to manage tags for repository in order to run this command
This will bump all packages version, tag current commit and push it.
There is a [CI job](https://github.com/wixplosives/engine/actions/workflows/npm.yml) that builds and publishes packages versions to npm.

This job is triggered on each commit and if current version is not yet published, it will publish it.

- create release note with tag created by lerna https://github.com/wixplosives/engine/releases