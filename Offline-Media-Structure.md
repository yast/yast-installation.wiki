# :warning: [WIP] The Expected Structure of the Offline Medium

- The medium is bootable (just like the usual SLE-15-Installer medium)
- There is no repository in the root of the medium, specifically there is no `/repodata/repomd.xml` file (RPM-MD repository) nor `/content` file (the old SUSE tags repository).
- The repositories are in subdirectories indexed in the `/media.1/products` file (just like in the SLE-15-Packages medium)