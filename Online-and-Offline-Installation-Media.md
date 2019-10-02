# :warning: [WIP]

The SUSE Linux systems are distributed as ISO images, there are basically these media types:

- **standard** - the medium contains one big repository with all packages
- **online** - the medium does not contain any repository, the repositories are added from the registration server after registering a base product
- **offline** - the medium contains several repositories with base products and addons, each repository is in a separate subdirectory

## Details

### The Online Medium

The online medium is very small and contains only the files needed for booting the system (kernel + initrd) and starting the installer (the inst-sys images).

#### The Base Products

Usually the available base products are read from the repository on the installation medium. But as the online medium does not contain any repository we have to use another source.

Currently the available base products are hard-coded in the `control.xml`, that is not optimal as it does not allow to change the products easily and we need to keep the products (and their versions) in sync with the SCC manually. In the future the base products should be read directly from the registration server, that will keep the products in sync and even allow to change the set of products after the release.

#### The Main Differences

The system must be first registered to have access to some repositories and packages. This is quite unusual as normally YaST have access to the packages very early in the installation process. The required some changes in the code and postponing some steps which require an installation repository.

### The Offline Medium

## The Code

### Checking the Type of the Medium

```ruby
# available since yast2-packager-4.2.25
require "y2packager/medium_type"

if Y2Packager::MediumType.online?
  # do something specific only on the online installation medium,
  # similarly there are `offline?` and `standard?` methods.
end

# when you need to handle all cases use Y2Packager::MediumType.type
case Y2Packager::MediumType.type
when :online
  # code for the online medium
when :offline
  # code for the offline medium
when :standard
  # code for the standard medium
else
  # just in case we add a new 
  log.error "Unknown installation medium type: #{Y2Packager::MediumType.type}"
end

```

### The Installation Workflow

## Implementation Details