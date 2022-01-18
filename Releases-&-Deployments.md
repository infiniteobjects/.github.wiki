## Dependency Tree

```
                                ┌───────────────┐
                                │               │
                        ┌─pr───▶│print-your-own │──────┐
┌───────────────┐       │       │               │      │       ┌───────────────┐
│               │       │       └───────────────┘      │       │               │
│     stack     │───────┼──────────────────────────────┼──pr──▶│ shopify-theme │
│               │       │       ┌───────────────┐      │       │               │
└───────────────┘       │       │               │      │       └───────────────┘
                        └─pr───▶│      ui       │──────┘
                                │               │
                                └───────────────┘
```


## Releasing a new version of a project, repo, or package
Most repos are set up with GitHub Workflows to cut a new version using Semantic Release.
- Merge all thoroughly-tested feature branches back to the appropriate parent branch, usually `main`
- Go to the repo where you want to create a new version
- Click the `Actions` tab
- Click `Semantic Release` ⟶ `Run workflow`
- Choose the branch you want to use
- Click `Run workflow`

## Testing a new version of an app used by the Shopify theme
Apps like Print Your Own or Artist Registry are instantiated by the Shopify Theme. This section details how to create an updated version on the staging theme for testing. To release, follow the directions in the next section as well.

- Follow above steps to make a new version of the app, and new versions of any dependencies (such as the `ui` library)
- In the `shopify-theme` repo, create a release branch titled `release/[release-id]` following the [branch naming convention](https://github.com/infiniteobjects/.github/blob/main/CONTRIBUTING.md#branch-naming)
- Bump relevant package versions in package.json
- Run `npm install`, ensure package-lock.json has been updated
- Commit `package.json` and `package-lock.json`
- PR & merge the release branch into `master`
- The updated app will now be available the [`io-staging`](https://infiniteobjects.com/?_ab=0&_fd=0&_sc=1&preview_theme_id=81332011097) theme in the production store

## Releasing a new version of the Shopify Theme
This section applies to releasing an updated app, or releasing other features added to the itself

- Merge all changes to the `master` branch of `shopify-theme`
- When merging to `master`, the Deploy [Sandbox|Staging|Development] Actions are run to update the theme on the respective environment
- Test with the [`io-staging`](https://infiniteobjects.com/?_ab=0&_fd=0&_sc=1&preview_theme_id=81332011097) theme (Admin > Themes > io-staging > Actions > Preview) on the production store
- To release, run the Semantic Release Action which will create a new version and run the **Deploy Production** Action
- Your new version is now live! 🎉



