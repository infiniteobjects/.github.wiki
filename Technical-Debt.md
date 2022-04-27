 <script type="module" src="https://cdn.infiniteobjects.com/ui/1.14.0/dist/io-ui/io-ui.js"></script>
 <link rel="stylesheet" href="https://cdn.infiniteobjects.com/ui/1.14.0/dist/io-ui/io-ui.css" />

| Item                                     | Priority | Reason                                                   | Affected                | Pivotal    | Difficulty | Note                                                                                 |
| :--------------------------------------- | :------- | :------------------------------------------------------- | :---------------------- | :--------- | :--------- | :----------------------------------------------------------------------------------- |
| Utilize Icon Library                     | NORMAL   | Library exists                                           | ui / pyo                | #182016742 | 1          | Import all ui icons to icons                                                         |
| Remove inline SVG                        | NORMAL   | Reduce build size, needs to exist in other apps          | ui / pyo / buy          | #182016869 | 1          | io-team-icon needs update                                                            |
| Deploy UI CDN AUTO                       | LOW      | We want to be able to access it without compiling        | ui                      | #182016915 | 2          | When does this happen? research tags `/${version}` & `/latest`                       |
| Deploy UI CDN MANUAL                     | LOW      | We want to be able to access it without compiling        | ui                      | #182016915 | 1          | Make an action to do it manually                                                     |
| Custom elements bundle                   | HIGH     | Deprecated and makes HUGE builds                         | ui / pyo / theme        | #182017039 | 2          | This also unlocks ui-library-react                                                   |
| Heft on theme                            | VERY LOW | Speeds up compiling and testing                          | theme                   | #182017111 | 2          | We want to update webpack config                                                     |
| Use ShopifyCLI on theme                  | LOW      | Unlocks reload, Theme kit is deprecated                  | theme                   | #182017144 |            | I truly don't know                                                                   |
| Create SASS utils                        | LOW      | We have copypasted code that does the same               | ui / pyo / buy / theme  | #182017155 | 1          | Maybe add it to core-lib-web?                                                        |
| Models have render references            | NORMAL   | We want to remove FFMPEG from the dependencies           | models                  | #182017186 | 1          | Add functions to other packages                                                      |
| Create status service                    | NORMAL   | We want to hit api/service-status                        | eth / top / infra / pyo | #181758682 | 1          | Just need to remove routes on services and add function to api gateway               |
| Extract topshot as library               | NORMAL   | We want to use it on scripts and apps                    | top                     | #181219057 | 2          | Also remove topshots specific models from data-types                                 |
| Extract ETH tokens as a library          | NORMAL   | We want to use it on scripts and apps (Payouts)          | eth                     | #181959561 | 2          | Should also use the ETH service package, call it open-sea tokens                     |
| Shopify service as a library             | HIGH     | We want to use it on scripts and apps                    | shopify-hook            | #180888584 | 2          | Add methods to fetch metadata                                                        |
| Use Cloud secrets                        | NORMAL   | Less boilerplate more consistent deployments and devops  | \*                      | #182017432 | 2          | Needs to update the deployment actions                                               |
| Create API package                       | LOW      | Would be nice to just call `api.eth.getAssets()`         | -                       | #182017472 | 1          | Would be great if we parse the api-spec                                              |
| Create ui-library-react                  | LOW      | Allow Hydrogen and NEXT to use UI in a reactive way      | -                       | #182017491 | 1          | If we use custom-elements we can just follow the tutorial on Stencil                 |
| Remove schemas from data-types           | LOW      | The Schemas are only used by models                      | types / models          | #181683642 | 1          | Literally copy paste                                                                 |
| <io-input> should be easy to use         | HIGH     | Shadow dom                                               | ui / theme              | #182017564 | ?          | Spike first                                                                          |
| Add <io-form> that works with shadow-dom | NORMAL   | Whatever solution to <io-input> will require some wiring | ui                      | #181450361 |            | Needs updated <io-input/>                                                            |
| Make logger to output GSC levels         | LOW      | Better logs = easy debug                                 | core-library            | #182017620 |            | Is easy to change the levels but the pretty formatter is made for the default levels |




### Missing Description


- [ ] Add User from proxy-app to models
- [ ] Add ArtistRegistry from proxy-app models
- [ ] Make nft-qrcodes repo to use the models from stack
- [ ] Move UI npm packages to stack by deleting them from their repos and archive the repo.
- [ ] Deploy functions without deploying packages
