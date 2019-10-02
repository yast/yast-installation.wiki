# :warning: [WIP]

The SUSE Linux systems are distributed as ISO images, there are basically these media types:

- **standard** - the medium contains one big repository with all packages
- **online** - the medium does not contain any repository, the repositories are added from the registration server after registering a base product
- **offline** - the medium contains several repositories with base products and addons, each repository is in a separate subdirectory

## Details

### The Online Medium

The online medium is very small and contains only the files needed for booting the system (kernel + initrd) and starting the installer (the inst-sys images with the YaST installer and needed tools).

#### The Base Products

Usually the available base products are read from the repository on the installation medium. But as the online medium does not contain any repository we have to use another source.

Currently the available base products are hard-coded in the `control.xml`, that is not optimal as it does not allow to change the products easily and we need to keep the products (and their versions) in sync with the SCC manually. In the future the base products should be read directly from the registration server, that will keep the products in sync and even allow to change the set of products after the release.

#### The EULA

The EULA (the product license) is read from the tarball archive from the media root. The expected tarball name is `license-<product>.tar.gz`.

#### The Main Differences

The system must be first registered to have access to some repositories and packages. This is quite unusual as normally YaST have access to the packages very early in the installation process. That required some changes in the code and postponing several steps which require an installation repository.

### The Offline Medium

The offline medium contains the installation system (the very same as the online medium) and several repositories with base products and addons.

#### The Main Differences



## The Code

### Checking the Type of the Medium

Because there are some fundamental differences between the installation media sometimes we need to do an action only on some specific medium type.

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

*Note: the media type detection does not work properly in an installed system,
if the code can be possibly executed outside the installation workflow then
add the `Stage.initial` condition:*

```ruby
if Stage.initial && Y2Packager::MediumType.online?
  # do something
end
```

### The Installation Workflow

The `control.xml` file which drives the installation process is the same for both online and offline media. But in some cases we need to change the order of the installer steps, run additional steps or skip some steps depending on the installation medium type. E.g. run registration on the online medium, but skip it on the offline medium.

There is no generic support in the `WorkflowManager` module, each module needs to be specifically adapted.

#### Examples

Snippet from the `control.xml` file:

```xml
<module>
    <!-- only on the Online installation medium -->
    <label>Registration</label>
    <name>scc</name>
    <arguments>
        <only>online</only>
    </arguments>
</module>
```

The `only` tag can contain multiple values separated by commas, e.g. `<only>online,offline</only>`. Alternatively you can use `<skip>` tag which has the opposite meaning, the step is skipped on the matching medium, e.g. `<skip>online</skip>`.

Snippet from the respective YaST client:

```ruby
# inst_scc.rb client code
require "y2packager/medium_type"

# this evaluates the current installation medium type and the "only" and "skip"
# arguments and returns `true` if the step should be skipped
if Y2Packager::MediumType.skip_step?
  log.info "Skipping the client on the #{Y2Packager::MediumType.type} medium"
  return :auto
end
```

## Implementation Details

:information_source: *For you reference here is the list of the pull requests which implemented the basic support for the online and offline media. The list might not be complete, there might be some more pull requests with later fixes or enhancements.*

### The Online Medium

- Medium type detection: https://github.com/yast/yast-packager/pull/472
- Tarball license support: https://github.com/yast/yast-yast2/pull/958 (https://github.com/yast/yast-yast2/pull/961)
- Reading products from the `control.xml` file: https://github.com/yast/yast-yast2/pull/962, https://github.com/yast/yast-yast2/pull/963
- Adjusted repository initialization, product license: https://github.com/yast/yast-packager/pull/474
- Adapted the registration step: https://github.com/yast/yast-registration/pull/444
- Updated product selection in the welcome screen: https://github.com/yast/yast-installation/pull/815
- Updated `control.xml` schema to allow specifying the base products: https://github.com/yast/yast-installation-control/pull/90, https://github.com/yast/yast-installation-control/pull/91
- Added the base products, updated the workflow: https://github.com/yast/skelcd-control-leanos/pull/40

### The Offline Medium

- Skip the registration step on the offline medium (on online as well): https://github.com/yast/skelcd-control-SLES/pull/126
- Fixed repository initialization: https://github.com/yast/skelcd-control-leanos/pull/42
- Fixed product selector and license confirmation: https://github.com/yast/yast-packager/pull/475
- Automatically offer the addons from the medium: https://github.com/yast/yast-add-on/pull/86
- Make products compatible: https://github.com/yast/yast-packager/pull/476
- Adapt the installer for the offline medium: https://github.com/yast/yast-installation/pull/819
- Do not add the empty repo from the root: https://github.com/yast/yast-packager/pull/477