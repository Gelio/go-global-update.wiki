Here is the list of steps to complete before releasing a new version:

1. Determine the next version according to [semver](https://semver.org/).
1. Push a commit to the `main` branch containing the following changes:
    1. Update [the `version` in `main.go`](https://github.com/Gelio/go-global-update/blob/426e883b08c0d989de42d660198db5853dc6adb9/main.go#L34) to the new version.
    1. Change the _Unreleased_ heading in [the CHANGELOG](https://github.com/Gelio/go-global-update/blob/main/CHANGELOG.md) to the new version. Include the current date in the YYYY-MM-DD format in the heading.
1. Create [a GitHub release](https://github.com/Gelio/go-global-update/releases) for the new version. Copy the changelog as the release description.

    Optionally, include some more information or screenshots.

## When the update the CHANGELOG?

Update the CHANGELOG in commits/pull requests directly. This way the change in the changelog is tried to the commit or pull request that introduced it. It is also easier to keep it up-to-date this way.