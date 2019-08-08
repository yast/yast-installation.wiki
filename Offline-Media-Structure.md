## The Expected Structure of the Offline Medium

Here is a short summary of the YaST expectations for the so called "offline installation medium".

### The Offline Medium

- The medium is bootable (just like the usual SLE-15-Installer medium)
- There is no repository in the root of the medium, specifically there is no `/repodata/repomd.xml` file (RPM-MD repository) nor `/content` file (the old SUSE tags repository). These files must NOT be present.
- The repositories are in subdirectories indexed in the `/media.1/products` file (just like in the SLE-15-Packages medium). The `/media.1/products` file MUST be present.

### Building the Medium

Some hints how to build an offline medium:

- Unpack the SLE15-Packages medium.
- You can customize the content of the final image, you can remove any repository or add a new repository. Just do not forget to update the `/media.1/products` file accordingly.
- Copy the boot files from the SLE-15-Installer medium (usually the `/boot` and `/EFI` directories, might be architecture dependent), the other files (README, documentation, etc...) from the Installer medium are not strictly required.
- Run command `mksusecd --create <target_ISO_file> <unpacked_dir>` to build the ISO image from the unpacked directory.

:warning: Note: You need an updated YaST installer and linuxrc otherwise the installer will fail after boot. Moreover the YaST support is not fully implemented yet...