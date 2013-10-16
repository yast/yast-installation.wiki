
Dependencies in Configuration Steps
===================================


language and keyboard:
- auto-detection affected by active network


EULA:
- affected by language


registration (unless skipped):
- requires active network


roles selection:
- affected by active network
- affected by registration


user configuration:
- affected by active network (if e.g. LDAP is still supported)


hostname configuration:
- affected by active network


timezone configuration:
- auto-detection affected by active network


time configuration:
- auto-detection whether system clock is UTC is affected by storage probing
  (for Windows partitions)


NTP configuration:
- requires active network


iSCSI activation:
- requires active network


FCoE activation:
- requires active network


storage configuration:
- affected by active DASD/zFCP
- affected by active multipath
- affected by active iSCSI
- affected by active FCoE


bootloader configuration:
- requires storage configuration
- affected by kdump configuration


detailed software selection:
- requires storage configuration (for space calculation)
- affected by language


kdump configuration:
- requires bootloader configuration


network configuration:
- affected by FCoE configuration (ifcfg STARTMODE, see fate #306855)
- affected by iSCSI configuration (ifcfg STARTMODE)



Since AddOns can modify the installation workflow they can also cause
additional dependencies.

