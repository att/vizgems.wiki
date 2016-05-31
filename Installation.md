# Introduction

VizGEMS can be installed on a variety of UNIX environments including Solaris and OSX, but it is primarily developed and used on Linux systems.

VizGEMS is installed from a single tar file. The tar file includes the installation scripts. The tar file name has the following pattern:

`vg.full.linux.<linuxflavor>.<version>.<yyyy>.<mm>.<dd>.tar`  

* linuxflavor contains the architecture type and linux distribution.
  * i386-32-rh4 - for 32-bit architectures on RedHat version 4
  * i386-64-rh6 - for 64-bit architectures on RedHat version 6
* version indicates the VizGEMS version, e.g. 0804
* yyyy, mm, dd indicate the specific package build date

An example package name could be: ﻿`vg.full.i386-64-rh6.v0812.2015.03.09.tar`.

This package contains all four components of VizGEMS. These are:

* **SYSTEM** - this is the main component. it contains the software used to receive and process all the data that VizGEMS collects: alarms, statistics, inventory, and other configuration data. This component also contains the base software used by all the other components.
* **WEB** - this component includes a web server and the CGI scripts and other web tools used to implement the VizGEMS web interface.
* **SCOPE** - this component contains the software used for collecting stats and alarms from all the managed systems. It includes several sub-components that use standard protocols to collect the data, such as: SSH, WMI, HTTP, SNMP, PING.
* **SNMP** - this component includes all the tools necessary to listen for (snmptrapd) and collect (snmpwalk) alarms and statistics using the SNMP protocol.

These components may all be installed on a single server, but for large installations it's advisable to spread them across several servers. VizGEMS uses the following terminology for these servers based on the components they use:

* **EMS server** - this server has the **SCOPE**, **WEB**, and **SYSTEM** components activated. This server receives data from the dedicated data collectors, processes it, performs alarm and statistical correlations, and forwards the results to other **EMS** and **VIZ** servers. The **SCOPE** component is meant to only monitor other VizGEMS servers and not the assets being managed (these are monitored by **SCOPE** servers). Also, the **WEB** component is not meant to be used for general user queries, just for configuring the VizGEMS installation.
* **VIZ server** - this server has the **SYSTEM** and **WEB** components activated. It receives data from **EMS** servers, does a minimal amount of processing (no correlations) and then responds to user queries on this data.
* **SCOPE server** - this server has only the **SCOPE** component activated. It collects data based on schedules downloaded to it by its controlling **EMS** and uploads that data to a list of **EMS** servers.
In a typical VizGEMS installation, there is one **EMS** server, several **SCOPE** servers, and several **VIZ** servers. How many of each kind are used depends on the amount of assets to monitor and the volume of user queries.

VizGEMS can be installed on both physical and virtual servers. **EMS** and **VIZ** servers may require large storage volumes to store its data. SCOPE servers have minimal disk requirements.

# Prerequisites

VizGEMS needs to be installed under a single account. It is recommended to create a dedicated account for this. The recommended name is user: vizgems, group: vizgems.

The account should be configured as a non-priviledged account. If other accounts need to access VizGEMS data, they need to be added to the VizGEMS group (e.g. vizgems) since the installation script blocks access to this data from other users.

Ensure that all servers that are part of an VizGEMS group (**EMS**, **VIZ**, **SCOPE** servers) can SSH to each other using the non-password mechanism. The **EMS** server needs to be able to SSH to **SCOPE** and **VIZ** servers, and **SCOPE** and **VIZ** servers need to be able to SSH to the **EMS**. Use the ssh-keygen tool to create a key on each server and then concatenate the necessary public keys into ﻿the appropriate `authorized_keys` files. For environments where **SCOPE** systems may be installed in untrusted networks, there is an VizGEMS option that eliminates the need for **SCOPE** servers to be able to SSH to the EMS.

It is recommended that all servers use a time sync service such as NTP. If that is not available, VizGEMS can implement a time adjustment mechanism. See the section on the TIMESYS configuration option later on in this section.

Optionally, the ksh binary included in the VizGEMS package can be installed as /bin/ksh. This is the official KornShell tool and is usually more up-to-date than the ones shipped by UNIX / Linux vendors.

# Installation Steps

Follow the following steps to start the installation process

* make sure you are logged in as the VizGEMS account
* create directory ~/vg_dist, copy the VizGEMS package in it, and cd to this directory
  * `mkdir ~/vg_dist`
  * `mv ﻿vg.full.i386-64.v0804.2012.03.09.tar ~/vg_dist`
  * `cd ~/vg_dist`
* to optionally install the included ksh binary as /bin/ksh
  * `tar xvf ﻿vg.full.i386-64.v0804.2012.03.09.tar vgkshinstall ksh`
  * `sudo /bin/ksh ./vgkshinstall`
* extract the main installation script
  * `tar xvf ﻿vg.full.i386-64.v0804.2012.03.09.tar vginstall`
* run the installation script
  * `./vginstall`

The script will ask several questions. When a question ends with a string in parentheses, that is the default response. The installation script saves the answers before exiting, so when installing an update later on it should be possible to take all the default responses. In fact, for subsequent upgrades, run the installation script with the -auto option: `./vginstall -auto`

* system name (uname -n or vip name) (DEFAULT)
  * This should be the name that VizGEMS will refer to this server in its inventory. It is typically recommended to use the output of the command: uname -n as this asset name. If the uname command returns the fully qualified hostname, use only the first component. One exception is when this server is set up as a failover server of another server. In this case, use the VizGEMS name for the primary server.
* system mode (ems, viz, scope) (DEFAULT)
  * Select what VizGEMS functions this server will perform. If this is to be a standalone server performing all the functions, choose ems.
* timezone (DEFAULT)
  * The timezone of this server, e.g. EST5EDT. Data is partitioned into different days based on this timezone.
* user name (DEFAULT)
  * The user id that will run this instance of VizGEMS
* group name (DEFAULT)
  * The group id that will run this instance of VizGEMS
* home directory (DEFAULT)
  * The home directory for this user
* VizGEMS directory (DEFAULT)
  * The root of the VizGEMS installation. This does not have to be under the home directory of this account.
* NFS mode (standalone, server, client) (DEFAULT)
  * A VizGEMS server can optionally access data on another VizGEMS server using NFS. A typical use for this is to have a large disk storage unit attached to one **VIZ** server out of a group of **VIZ** servers so that this server can hold historical data. When a request for data comes in on any of the other servers, they will use this server's storage unit to get the data. The default is standalone.
* software version to install:
  * after this line the script will print a list of all the available packages that can be installed, one package per line preceeded by a number. Type the number of the version to install and press Return.
* install scopes package(DEFAULT)
* activate scopes package(DEFAULT)
  * Install and optionally activate the **SCOPE** component. The defaults for these two questions depend on the type of server (**EMS**, **VIZ**, **SCOPE**).
* install snmp package(DEFAULT)
* activate snmp package(DEFAULT)
  * Install and optionally activate the **SNMP** component. The defaults for these two questions depend on the type of server (**EMS**, **VIZ**, **SCOPE**).
* install system package(DEFAULT)
* activate system package(DEFAULT)
  * Install and optionally activate the **SYSTEM** component. The defaults for these two questions depend on the type of server (**EMS**, **VIZ**, **SCOPE**).
* install www package(DEFAULT)
* activate www package(DEFAULT)
  * Install and optionally activate the **WEB** component. The defaults for these two questions depend on the type of server (**EMS**, **VIZ**, **SCOPE**).

The following questions will only appear if the **WWW** component is activated.

* protocol (http/https) (DEFAULT)
  * Use plain HTTP or the more secure HTTPS protocol. If you use the HTTPS protocol you will need to acquire and install SSL certificates.
* web host name (DEFAULT)
  * The hostname of this web server. This should be the fully qualified DNS name of the server, unless the server is part of a group of servers operating behind a load balancer. In that case the name should be the one corresponding to the shared IP address.
* web host port (DEFAULT)
  * The port number to run the server on. This is typically 80 (HTTP) or 443 (HTTPS).
* web errors email (DEFAULT)
  * An email that gets displayed on client web browsers when an operation fails.
* use OSM geomaps (y/n)
  * whether to use OpenStreetMap maps or the original VizGEMS line-drawn maps
* full URL of OSM tile server (DEFAULT)
  * (only if OSM maps are selected) the URL of the OSM server. see OSM documentation

The default authentication used by VizGEMS is browser-based, where the client browser pops up a window asking for a user name and password to use. The following questions allow for two extra authentication mechanisms to be used. Regardless of which mechanism is used, a user must have a VizGEMS id to access the system.

* allow internal cookie access (y/n) (DEFAULT)
* internal cookie idle timeout in sec - use 0 for no timeout (DEFAULT)
  * This is a cookie-based authentication method managed completely by VizGEMS. If the timeout is set to a non-zero value, and there is no communication for that many seconds, the session is terminated.

* allow at&t e-access (y/n) (DEFAULT)
  * Use the AT&T single sign-on mechanism

* allow at&t cloud-access (y/n) (DEFAULT)
* cloud authorization URL (DEFAULT)
* cloud authorization info (user:pass) (DEFAULT)
  * Use the AT&T cloud portal authentication system

* allow ebig access (y/n) (DEFAULT)
* ebig authorization URL (DEFAULT)
  * use the AT&T EBIG authentication system

* allow business direct access (y/n) (DEFAULT)
  * If enabled this allows at&t Business Direct accounts to access the VizGEMS server.
* ﻿ip address or subnet of b.d. server (DEFAULT)
  * Only displayed when Business Direct access is enabled. It should be set to the IP address of the Business Direct server. Only requests from that IP address will use the BD authentication.

* url prefix for access from portals (DEFAULT)
  * Only displayed when Business Direct, EBIG or Cloud access is enabled. They insert a prefix into each URL they send to the VizGEMS system and also use this prefix to tell that a request from a customer browser is meant for the VizGEMS system.

The following questions ask to delete older versions of the VizGEMS software. It is generally safe to do so. The version that is currently running is never deleted.

* remove old versions of the scopes software(DEFAULT)
* remove old versions of the snmp software(DEFAULT)
* remove old versions of the system software(DEFAULT)
* remove old versions of the www software(DEFAULT)

After this point the actual installation begins.

* stop all running processes(y)
  * Answer y when you are ready to stop the system and do the update. Several lines will be displayed showing the various components being stopped. Then several lines will be displayed showing the installation script customizing all the configuration scripts based on the answers given.
* restart all processes(y)
  * Answer y if there were no errors printed up to this point. This will re-enable all the VizGEMS components to run.
  * If this was the first installation run, or if you changed which components of VizGEMS are activated, you will see several messages indicating that entries are missing from the crontab list of this account. See below for instructions.
* delete ./vginstall (y/n) (y)
  * Asks to delete the install script. This is to avoid using an older install script with a newer package.

VizGEMS uses the system CRON service to launch its various actions. At the end of an installation run the install script leaves a file called `vginstall.cron.new` in the current directory. This file contains all the actions necessary for VizGEMS to function. If the crontab entry for this account only contains VizGEMS actions, simply run: `crontab -r vginstall.cron.new` to install these actions. Otherwise run: `crontab -e` to edit the crontab list and add / remove the appropriate lines. Even though it looks like VizGEMS actions execute every 5 minutes, they in fact are started only once and continue running. What happens every 5 minutes is that a check is run to ensure that the actions are still running and if for some reason they are not then they are restarted.

# Post-Installation

In the rest of this document, `$ROOT` represents the location where VizGEMS was installed.

After each install or upgrade, it is recommended to go to each data directory and run 2 scripts: `./etc/checkfilelist` and `./etc/checkinitial`. The first script identifies any files in the filesystem that were not in the package file list. Any files listed by these tools should be checked to decide if they are really meant to be present. Special care should be taken with files under the web directories, `$ROOT/data/www/proj/vg/cgi-bin-members` and `$ROOT/data/www/htdocs/proj/vg`, since such scripts may exposed proprietary information to unauthorized users. The second script checks for differences between customized files (see below) and their shipped copies. Such changes are meant to exist, but sometimes there are new features added to the package files that should be added to the customized files.

Each software component has one or more files that may be customized after installation. Such files are shipped in the VizGEMS package with the extra suffix _initial, e.g. `propdata.info_initial`. The installation script copies these files to the name without the suffix, e.g. `propdata.info_initial` will be copied to `propdata.info`, if the target file isn't present (usually only the first time VizGEMS is installed). From then on administrators can edit these files and the installation script will not overwrite their changes.

ONLY files that are shipped with the _initial suffix should be modified. Changing other files may cause VizGEMS to not work properly.

If the `checkinitial` script identifies a file that has a change that is incompatible with the current version of the system, first make a copy of the active file (e.g. `propdata.info`), then remove the file (make sure VizGEMS is stopped before doing this), then run the `vgfileconfig` script on the initial file: `~/vg_dist/vgfileconfig ~/vizgems/data/system/etc/propdata.info_initial`. Then port any changes from the previous active file to the new one. Make sure to restart VizGEMS afterwards. This situation should not arise very often, these files are stable, but when some change is necessary, the installation script makes sure to make that change automatically.

The following section describes the list of files that can be edited manually. There are several other files that can be customized using the VizGEMS Web interface.

## SYSTEM Component ($ROOT/data/system)

* `dpfiles/alarm/ce.prefix` - edit this file to specify the string to prefix alarm correlation ids with. Only used on **EMS** systems. It is a good idea to set this to the VizGEMS system name of the current server, so that when alarms are displayed, the correlation id will show which **EMS** processed the alarm.
* `dpfiles/config.sh` - this file includes many system parameters. The PROP* parameters direct the system to do or not do several optional jobs, such as forwarding alarms to **VIZ** servers. These variables only turn these features on or off. File `etc/propdata.info` defines the specific parameters for these propagation jobs. Also, if the parameter STANDBYMODE is set to 'y', no propagation is performed since this indicates that this system is a hot standby system and not the active one.
* `etc/checklogs.info` - this file defines a list of email address to send log errors to. VizGEMS logs are searched every 15 mins, 60 mins, and 24 hrs, and any unexpected entries are emailed to the list of email addresses. The special email account log can be used to cause the contents of such emails to also get saved locally in the logs directory by adding the file pattern checklogs_<level>.<date>.log to the corresponding email entries.
* `etc/propdata.info` - this file defines the specific parameters for some of the optional data propagation jobs specified in `dpfiles/config.sh`.
* `etc/scopepoll.info` - this file defines the host and directory information of a list of **SCOPE** systems which are not able to initiate SSH connections to the **EMS** due to security restrictions. The **EMS** will periodically poll these **SCOPE** systems for new data and copy them over.
* `uifiles/dataqueries/actions.txt` - this file contains a list of actions to present to the user when the user selects the Actions menu option on a VizGEMS web page.
* `uifiles/dataqueries/queries.txt` - this file contains the list of available queries. Only queries specified in this file may be executed by the user.
* `uifiles/homehelper.sh` - this script can be used to override what options are presented to a user in the VizGEMS home page. _To have this script be used, it must be made executable_.
* `uifiles/homequeries.txt` - this file defines a list of standard queries to present the user in the home page. Unlike the `homehelper.sh` script which can modify the entire home page, the contents of this file are displayed in the Quick Links section of the home page.
* `uifiles/dataqueries/setup.sh` - this file can be used to turn VizGEMS's federated mode on. By specifying a list of SSH-style host/paths, the system is directed to push any queries to these other systems and retrieve the results. For this to work, ensure that the current system can ssh to these remote VizGEMS systems without a password.

## WEB Component ($ROOT/data/www)

﻿* `etc/checklogs.info` - this file is similar to the one for **SYSTEM**, except that it applies to the **WEB** component. it primarily checks the web server logs.

## SCOPE Component ($ROOT/data/scopes)

* `etc/checklogs.info` - this file is similar to the one for **SYSTEM**, except that it applies to the **SCOPE** component.
* `etc/scheduler.info` - this file contains configuration parameters for the data collector tool. A parameter that may need changing is the maximum number of parallel collection jobs to have running.
* `etc/timediff.info` - this file can specify the name of the **EMS** to use to time-sync with. This should be used only if the **SCOPE** server is not able to use NTP to time-sync.
* `etc/upload.info` - ﻿this file is similar to `etc/propdata.info` for **SYSTEM**, except that it applies to the communications between a scope and a list of **EMS** systems. The scope will upload its alarms, stats, and inventory records to that list of **EMS** systems.
