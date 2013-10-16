Here are the requirements and possibilities for a new Yast installer.

Requirements
------------
The implementation proposal is designed using these
[[requirements|New Installer: SLE12 Installer Workflow]] from *SLE 12 Installer*
group.

Here is the list of [[user stories|New Installer: User Stories]],
[[use cases|New Installer: Use Cases]],
and [[supported scenarios|New Installer: Supported Scenarios]].

Installer Task
--------------
Installer has to deploy a new system to real or virtual hardware as easy
as possible, as fast as possible, and as reliable as possible.

Proposal Documents
------------------

### Installer in General ###
- [[Automatic installation|New Installer: Autoinstallation]]
- [[Extending the installer|New Installer: Extending]]
- [[Live installation|New Installer: Live Installation]]
- [[KIWI and Studio Image Deployment|New Installer: Kiwi Image Deployment]]
- [[Installation from images|New Installer: Tarball Images]] to speed-up the installation
  process
- Access to the system, so called [[SCR|New Installer: SCR]]
- [[System configuration file|New Installer: System Config File]]
- [[Roles|New Installer: Roles]]
- [[Glossary]]

### Autodetection ###
- Autodetection of timezone, country, and language via [[Geo IP|New Installer: GeoIP]]
- Automatic [[NTP Setup|New Installer: NTP]]

Research Documents
------------------
- [[Scripting languages|New Installer: Instsys Languages]] in the current installer
