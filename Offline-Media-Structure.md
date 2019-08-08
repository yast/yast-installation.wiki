# :warning: [WIP] The Expected Structure of the Offline Medium

Here is a short summary of the YaST expectation for the so called "offline installation medium".

### The Offline Medium

- The medium is bootable (just like the usual SLE-15-Installer medium)
- There is no repository in the root of the medium, specifically there is no `/repodata/repomd.xml` file (RPM-MD repository) nor `/content` file (the old SUSE tags repository). These files must NOT be present.
- The repositories are in subdirectories indexed in the `/media.1/products` file (just like in the SLE-15-Packages medium). The `/media.1/products` file must be present.

### Building the Medium

- Unpack the SLE15-Packages medium
- You can customize the content if the final image, you can remove any repository or add a new repository. Just do not forget to update the `/media.1/products` file.
- Copy the boot file from the SLE-15-Installer medium (`/boot`, `/EFI`)

:warning: Note: You need an updated YaST installer and linuxrc otherwise the installer will fail after start.