# System Role

A new step during the installation of SUSE Linux allows to quickly adjust several settings proposed for the installation:

* **Default System** - Nothing is modified compared to plain installation
* **KVM Virtualization Host** - A system with KVM pattern, /home does not get a separate partition
* **Xen Virtualization Host** - A system with Xen pattern, /home does not get a separate partition

## Defining Roles

System Roles are defined in the `control.xml` file present in the root of the installation medium. See the [control file documentation](https://github.com/yast/yast-installation/blob/master/doc/control-file.md#system-roles).

## Availability and References

System Roles are implemented in yast2-installation-3.1.174, which will land in the upcoming SLES12-SP2.
They were requested in [FATE#317481](https://fate.suse.com/317481).

## Screenshots

In the installation workflow, after the Registration and optional Add-ons, we come to selecting the System Role:
![system-role-mar14](https://cloud.githubusercontent.com/assets/102056/13773178/460729c4-ea98-11e5-95e7-1a8d90729ff1.png)
Then in the next step we can see the effect. It is either the Default System:
![system-role-mar14-default-red](https://cloud.githubusercontent.com/assets/102056/13773206/686ef03c-ea98-11e5-819e-19b17b845195.png)
or the KVM Virtualization Host:
![system-role-mar14-kvm-red](https://cloud.githubusercontent.com/assets/102056/13773213/760479f6-ea98-11e5-86e1-ffa08cbb9afd.png)
