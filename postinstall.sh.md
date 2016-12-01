# postinstall.sh

With `postinstall.sh` you start the post-installation steps.

Set the variables `BASE` and `TYPE` in the bash script or with the options `-b` and `-t`. The variables are needed later for the generation of the other scripts (`before.sh`, `after.sh` and `packages.list`).

In addition the following variables are determined. These can also be used for later generation.

* HOSTNAME_FQDN → `hostname -f`
* OPERATING_SYSTEM → Various checks
* OPERATING_SYSTEM_TYPE → `uname`
* ARCHITECTURE → `uname -m`

## Usage

	Usage: postinstall [-t <TYPE>] [-b <BASE>] [-h]:
		[-t <TYPE>] sets the type of installation
		[-b <BASE>] sets the base url or dir
		[-h]        displays help

Example: `postinstall.sh` or `postinstall.sh -t workstation`

## Generation

To generate the package lists and scripts, `postinstall.sh` looks at a number of places after configuration files.

* BASE
* BASE/HOSTNAME_FQDN
* BASE/TYPE
* BASE/OPERATING_SYSTEM
* BASE/OPERATING_SYSTEM/TYPE

Check out this repository to understand it better.

### Example

Suppose you installed Fedora (Red Hat) Linux on your server with hostname (`HOSTNAME_FQDN`) `myserver.domain.local`.
So your operating system (`OPERATING_SYSTEM`) would be `REDHAT`.

The default type of installation (`TYPE`) is `server`.

If you now run `postinstall.sh` as root the following locations are tested:

Package list:

* /base/packages.list
* /base/__myserver.domain.local__/packages.list
* /base/__server__/packages.list
* /base/__REDHAT__/packages.list
* /base/__REDHAT__/__server__/packages.list

Before script:

* /base/before.sh
* /base/myserver.domain.local/before.sh
* /base/server/before.sh
* /base/REDHAT/before.sh
* /base/REDHAT/server/before.sh

After script:

* /base/after.sh
* /base/myserver.domain.local/after.sh
* /base/server/after.sh
* /base/REDHAT/after.sh
* /base/REDHAT/server/after.sh

When the generation has been completed, everything is started in the following order:

* Run before script
* Install packages
* Run after script

In our example this would be:

* Before
	* Get primary user group from user (`nils`)
	* Create private SSH key
* Packages
	* Several...
* After
	* SSH Daemon Configuration
	
If we change the type of installation (`postinstall.sh -t workstation`) to `workstation`, Spotify is installed:

* Before
	* Get primary user group from user (`nils`)
	* Create private SSH key
	* Installing RPM Fusion free and nonfree repositories
* Packages
	* Several... and Spotify
* After
	* Nothing