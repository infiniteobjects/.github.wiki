# Rush 
## Monorepo Structure

```                                                                                          
┏━━━━━━━━━━┓          ┌────────────────┐                                                     
┃  /root   ┃────┬────▶│  /apps         │                                                     
┗━━━━━━━━━━┛    │     └────────────────┘                                                     
                │     ┌────────────────┐                                                     
                ├────▶│  /cli          │                                                     
                │     └────────────────┘                                                     
                │     ┏━━━━━━━━━━━━━━━━┓        ┌──────────────────┐                         
                ├────▶┃  /common       ┃───┬───▶│  /autoinstallers │                         
                │     ┗━━━━━━━━━━━━━━━━┛   │    └──────────────────┘                         
                │     ┌────────────────┐   │    ┌──────────────────┐                         
                ├────▶│  /functions    │   ├───▶│  /changes        │                         
                │     └────────────────┘   │    └──────────────────┘                         
                │     ┌────────────────┐   │    ┏━━━━━━━━━━━━━━━━━━┓       ┌────────────────┐
                ├────▶│  /libraries    │   ├───▶┃  /config         ┃───┬──▶│  /firebase     │
                │     └────────────────┘   │    ┗━━━━━━━━━━━━━━━━━━┛   │   └────────────────┘
                │     ┌────────────────┐   │    ┌──────────────────┐   │   ┌────────────────┐
                ├────▶│  /prototypes   │   ├───▶│  /git-hooks      │   ├──▶│  /pm2          │
                │     └────────────────┘   │    └──────────────────┘   │   └────────────────┘
                │     ┌────────────────┐   │    ┌──────────────────┐   │   ┏━━━━━━━━━━━━━━━━┓
                ├────▶│  /repo-scripts │   ├───▶│  /reviews        │   └──▶┃  /rush         ┃
                │     └────────────────┘   │    └──────────────────┘       ┗━━━━━━━━━━━━━━━━┛
                │     ┌────────────────┐   │    ┌──────────────────┐                         
                ├────▶│  /services     │   └───▶│  /scripts        │                         
                │     └────────────────┘        └──────────────────┘                         
                │     ┌────────────────┐                                                     
                ├────▶│  /tools        │                                                     
                │     └────────────────┘                                                     
                │     ┌────────────────┐                                                     
                ├────▶│  /web-configs  │                                                     
                │     └────────────────┘                                                     
                │     ┌────────────────┐                                                     
                ├────▶│  DockerFile    │                                                     
                │     └────────────────┘                                                     
                │     ┌────────────────┐                                                     
                ├────▶│  firebase.json │                                                     
                │     └────────────────┘                                                     
                │     ┏━━━━━━━━━━━━━━━━┓                                                     
                └────▶┃  rush.json     ┃                                                     
                      ┗━━━━━━━━━━━━━━━━┛                                                     
```                                                                                          


### Configuration Files

| File(s)                                  | What it does                    |
| :--------------------------------------- | :------------------------------ |
| rush.json                                | The main configuration file for Rush |
| common/changes/...                       | Storage for the `rush change` command |
| common/config/rush/.npmrc                | If you need custom settings for "npm install" (e.g. NPM registry mappings), put them in this file.  Rush will copy this file into the **common/temp/** folder. |
| common/config/rush/shrinkwrap.yaml | The shrinkwrap file when your package manager is PNPM. |
| common/config/rush/command-line.json  | Used to define custom commands |
| common/config/rush/browser-approved-packages.json   | Used by the **approvedPackagesPolicy** setting from rush.json |
| common/config/rush/nonbrowser-approved-packages.json   | Used by the **approvedPackagesPolicy** setting from rush.json |
| common/config/rush/common-versions.json  | Used to specify versions that affect all projects in a repo. |
| common/config/rush/version-policies.json  | Controls how `rush publish` works. |


## Rush Commands

Your daily workflow only needs a few Rush commands:

```sh
# Pull the latest changes from Git
$ git pull

# Install NPM packages as needed
$ rush update

# Do a clean rebuild of everything
$ rush rebuild

# Work on one project
$ cd ./my-project

# Let's assume there is a "start" script in the package.json.
# (To see the available commands, type "rushx" by itself.)
$ rushx start
```

### Default Commands

| command              | What it does                                                                                                                  |
| :------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| add                  | Adds one or more dependencies to the package.json and runs rush upgrade.                                                      |
| change               | Records changes made to projects, indicating how thepackage version number should be bumped for the nextpublish.              |
| check                | Checks each project's package.json files and ensures that all dependencies are of the same version throughout the repository. |
| deploy               | Prepares a deployment by copying a subset of Rush projects and their dependencies to a target folder                          |
| init                 | Initializes a new repository to be managed by Rush                                                                            |
| init-autoinstaller   | Initializes a new autoinstaller                                                                                               |
| init-deploy          | Creates a deployment scenario config file for use with "rush deploy".                                                         |
| install              | Install package dependencies for all projects in the repo according to the shrinkwrap file                                    |
| link                 | Create node_modules symlinks for all projects                                                                                 |
| list                 | List package information for all projects in the repo                                                                         |
| publish              | Reads and processes package publishing change requests generated by "rush change".                                            |
| purge                | For diagnostic purposes, use this command to delete caches and other temporary files used by Rush                             |
| scan                 | When migrating projects into a Rush repo, this command is helpful for detecting undeclared dependencies.                      |
| unlink               | Delete node_modules symlinks for all projects in the repo                                                                     |
| update               | Install package dependencies for all projects in the repo, and create or update the shrinkwrap file as needed                 |
| update-autoinstaller | Updates autoinstaller package dependencies                                                                                    |
| version              | Manage package versions in the repo.                                                                                          |
| build                | Build all projects that haven't been built, or have changed since they were last built.                                       |
| rebuild              | Clean and rebuild the entire set of projects.                                                                                 |

### Custom Commands 

| command     | What it does                                                                               |
| :---------- | :----------------------------------------------------------------------------------------- |
| build:watch | Build projects and watch for changes                                                       |
| emulators   | Starts the Firebase emulators                                                              |
| test-e2e    | Runs tests using the firebase emulators                                                    |
| test        | Runs Tests                                                                                 |
| prettier    | Used by the pre-commit Git hook. This command invokes Prettier to reformat staged changes. |
| docs        | Builds the docs                                                                            |
| readme      | Updates README.md                                                                          |


