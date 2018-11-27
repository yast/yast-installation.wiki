# Summary

This is related to https://fate.suse.com/325482

## Use Case

Admin on a remote site, with limited bandwidth, would like to allow installation only with data he has to download anyway in order to patch the systems or install additional packages (repositories on SMT/RMT).

In order to do that, installer needs to be able to install the system while getting only the repositories returned form the registration server.

The feature is about minimizing the need to download the installation DVD. We just ideally need inst-sys and then an installation repository coming from SCC/RMT.

## Linuxrc

### 1. Image loading

Linuxrc loads the YaST inst-sys images and files from the `/boot/<arch>/`, like `common`, `root` or `control.xml`, for loading these files it uses the `install=` boot parameter.

**Solutions**

- It's possible to specify the `instsys=` boot option to point to the inst-sys images, see the [documentation](https://en.opensuse.org/SDB:Linuxrc#p_instsys). But the `install=` option still cannot be empty, linuxrc insists on this option and interactively asks for the installation repository. It seems this option should be changed to an optional parameter.

### 2. /etc/install.inf

Linuxrc builds the installation repository URL and saves it as the `ZyppRepoURL` value into the `/etc/install.inf` file for YaST.

**Solutions**

The option should not be saved into the file when the `install=` boot option was not used. (This depends on the previous issue.)

## YaST

### 1. Self-update

 The self-update code evaluates the available base products and sends the base product to SCC to get the self-update repository. If the base product is not found it uses the fallback URL from the `control.xml`, this means it will not work correctly when using an SMT server.

**Solutions**

- We already have `<self_update_id>SLES</self_update_id>` in the `control.xml`, also add the product version there. (As we will need this information anyway for the registration server to get the available base products this looks like a good solution.)

### 2. Fallback URL
YaST uses the default `cd:///` installation repository if the `ZyppRepoURL` value is missing or is empty (see the [code](https://github.com/yast/yast-packager/blob/master/src/modules/InstURL.rb#L142-L147)).

### 3. Initial Repo for the Product Selection

YaST wants to create the initial installation repository, if it fails the user can fix the URL manually. If it still cannot be added then the installation aborts. ([code](https://github.com/yast/yast-packager/blob/master/src/modules/Packages.rb#L1265), [code](https://github.com/yast/yast-packager/blob/master/src/lib/y2packager/clients/inst_repositories_initialization.rb#L41-L45))


### 4. Adding the Repo in the System Probing Step

The system probing step also adds the installation repository, when it fails then YaST aborts. ([code](https://github.com/yast/yast-installation/blob/master/src/lib/installation/clients/inst_system_analysis.rb#L226-L231))

### 5. Installation Workflow

The initial `control.xml` file defines the installation steps only upto to the system analysis step. The later steps are defined in the `installation.xml` files for each respective base product.

- Make the base products available as soon as possible
  - Add all `installation.xml` files into the inst-sys (resolve the file conflict)
  - New files or fixed versions can be added via the self-update mechanism

- Ask the registration server for the base products, download the `installation.xml` files from the server. (That does not provide much value, we can already do it via the self update as mentioned in the previous item.)

### 6. Base Product Selection

We somehow need to select the base product, normally it is part of the welcome screen. However, it reads the products from repository, we need to read them directly from inst-sys.

### 7. Registration

Similar to the previous step, registration registers the selected base product. As no libzypp product is available yet we need to read that information from elsewhere (stored in the previous step).

### 8. Product License

After selecting the base product we display the license confirmation dialog.

But currently the product license is read from the RPM product package via libzypp, but without the installation repository available yet the packages cannot be used.

The question is how to solve this?

- Include also the release packages (with licenses) in the inst-sys?
- Display the license confirmation later, *after* registration? Um, that would be quite strange...  :confused:
- Or ... ???? :

# TODO

-  The list of to do tasks is in the https://trello.com/c/s1GHT3sq/2622-implementation-of-fate-325482-allow-installation-from-registered-channels card.
