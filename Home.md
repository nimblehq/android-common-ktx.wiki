Welcome to the android-common-ktx wiki!

### List of extensions:

- Activity Extensions
- Context Extensions
- View Extensions
- TextView Extensions
- Toast Extensions
- String Extensions
- SharedPreferences Extensions
- Date Extensions
- TypedArray Extensions

### How to contribute:

- Open new issue with kind of issue you want to report: Bug, Feature, Chore
- Open branch with Nimble [ branch convention](https://nimblehq.co/compass/development/version-control/branch-management/)
- Commit changes to follow Nimble [ commit convention](https://nimblehq.co/compass/development/version-control/committing-code/)

Ex: You want to add the updates following created issue with id `1`

- Branch: `feature/1-add-new-extension`
- Commit: `[#1] Add new extension`

### Release projects:

Following our [release convention](https://nimblehq.co/compass/development/version-control/release-management/) about versioning, release branch, ... to process for publishing new version with release tag: =

- Check out new branch from `develop` : `release/0.1.0`
  - 0.1.0 is the release number with created milestone

- Create new PR to merge `release/` branch to `main`

![image](https://user-images.githubusercontent.com/6950766/144826705-8cc0bc6c-4666-453f-bef4-754e18636f24.png)

- Once the release PR merged, visit [jitpack](https://jitpack.io/#nimblehq/android-common-ktx) to verify build status

![nimblehq___android-common-ktx](https://user-images.githubusercontent.com/6950766/144826756-b752d49e-f073-4ae0-bc2e-9b78825a6ba6.jpg)