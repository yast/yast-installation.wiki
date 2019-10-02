# :warning: [WIP]

The SUSE Linux systems are distributed as ISO images, there are basically these media types:

- **standard** - the medium contains one big repository with all packages
- **online** - the medium does not contain any repository, the repositories are added from the registration server after registering a base product
- **offline** - the medium contains several repositories with base products and addons, each repository is in a separate subdirectory

## Details

### The Online Medium

#### The Base Products

Usually the available base products are read from the repository on the installation medium. But as the online medium does not contain any repository we have to use another source.

Currently the available base products are hard-coded in the `control.xml`, that is not optimal as it does not allow to change the products easily and we need to keep the products (and their versions) in sync with the SCC manually. In the future the base products should be read directly from the registration server, that will keep the products in sync and even allow to change the set of products after the release.

### The Offline Medium

## The Code

## Implementation