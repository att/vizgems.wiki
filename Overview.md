# VizGEMS Components

VizGEMS is designed to be flexible. It consists of three components that can all be installed on a single server, or split in different combinations across multiple servers. Small installations can run on a single small server but as the size of the data and the number of concurrent users increase, the installation can be expanded with multiple data collectors and multiple web servers. The three components are:

* **SYSTEM** - this is the main data processing component. It receives data from **SCOPE** components. It also performs passive data collection, such as receiving SNMP traps and SYSLOG messages. The **SYSTEM** component processes and stores the raw alarm and statistics records and also performs various analytical algorithms on them, such as alarm correlation and statistical profiling and adds the results of these algorithms to the data the user can access. All data is available to users to browse through the **WEB** component. **SYSTEM** also handles all the interactions with other servers, such as the ticketing system.
* **WEB** - this component enables users to explore the alarm and statistical data processed by the **SYSTEM** component. It works on most modern browsers, including the ones on smartphones like the iPhone. This component is also used for managing the VizGEMS instance itself.
* **SCOPE** - this is the active data collection component. It uses a variety of remote protocols, like SSH, SNMP, and WMI, to connect to the monitored devices and collect performance statistics and to also check for alarm conditions. It forwards all the collected data to one or more **SYSTEM** components. Each **SCOPE** has a controlling **SYSTEM**. This **SYSTEM** sends the scope the list of devices to monitor and what exactly to monitor on them.

Depending on what combination of components a server has, it can be classified as one of the following types:

* **EMS server** - this server has the **SCOPE**, **WEB**, and **SYSTEM** components activated. This server receives data from the data collectors, processes it, performs alarm and statistical correlations, and forwards the results to **VIZ** servers. The **SCOPE** component is meant to only monitor other VizGEMS servers and not the assets being managed (these are monitored by the dedicated **SCOPE** servers). Also the **WEB** component is not meant to be used for general user queries, just for configuring the VizGEMS installation. Multiple **EMS** servers may exist in a single VizGEMS installation, but one of them must be designated as the master **EMS** server. All the other **EMS** servers get their configuration updates from the master. The master server however does not send alarm and statistics data to the other **EMS** servers, only to **VIZ** servers (and only if the cluster is not operating in Federated mode). **EMS** servers get their alarm and statistics data from **SCOPE** servers. An **EMS** server can be configured as a hot backup for another **EMS** server. Such a server must be given the same VizGEMS system name as the primary server. All the other configuration setting must also match the primary, except for the STANDBYMODE setting which must be set to 'y'.
* **VIZ** server - this server has the **SYSTEM** and **WEB** components activated. It receives data from **EMS** servers, does a minimal amount of processing (no correlations) and then responds to user queries on this data. A **VIZ** server may receive alarm and statistics data from several **EMS** servers and present a combined view to users. When the cluster is operating in Federated mode, **EMS** servers do not actually send any alarm or statistics data to the **VIZ** servers, the **VIZ** servers propagate the queries back to the **EMS** servers, get the results from each individual server, combine them, and construct the query response. Multiple **VIZ** servers can be put behind a load balancer to share the load of user requests.
* **SCOPE** server - this server has only the **SCOPE** component activated. It collects data based on schedules downloaded to it by its controlling **EMS** and uploads that data to a list of **EMS** servers. This list typically contains the controlling **EMS** and optionally the **EMS** that acts as a backup for the primary **EMS**.

Communication between VizGEMS servers is done via SSH. SSH keys should be set up on all the servers to allow password-less logins. For security reasons it is not recommended to allow any server to login to any other server. Only the connections specified in the `upload.info` (**SCOPE**) or `propdata.info` (**EMS**/**VIZ**) files need to be set up for automatic logins.

# Common Component Features

All VizGEMS components follow a common set of base rules.

* **Directory layout** – the installation script asks for the location to install VizGEMS. The default location is the directory vizgems under the home directory of the account: `~/vizgems`. Under this directory there are two subdirectories: `sw` and `data`. Each component stores all its software tools under the `sw` subdirectory and all its data files under the `data` subdirectory: `sw/system`, `data/system`, etc. a symbolic link is created under the `sw` subdirectory, pointing to the latest version of the software: `sw/system/current` → `sw/system/vg.system.linux.i386-64.v07x.2010.03.01.sw`. The data directory of each component contains at least 2 directories: `etc` and `logs`. The `etc` directory contains various scripts including the main execution scripts of the component. The `logs` directory contains all the logs of all the actions performed by the component.
* **Execution** – all VizGEMS tools are invoked by the system cron mechanism. Running: `crontab -l` will show all the active jobs. These tools use a locking mechanism to ensure that only one instance of each tool is running at a time. The problem this solves is that if a job is scheduled to run for example every 5 mins, the run that started at 10:05 may not have finished by 10:10 when cron would invoke it again. Having two instances of a job running at once may cause data corruption. The locking mechanism looks for a special lock file, different for each job. For example, `lock.proc.alarm` is the lock file used by the alarm processor. If the lock file is there, then the new job instance terminates without doing any work. For tools that need to run very frequently, their cron jobs do not terminate; they invoke their action, wait for it to finish, wait for a few extra seconds, then repeat the cycle. So even though some jobs appear to run every 5 mins, the first instance of the job will run continually and any subsequent invocations will notice the presence of the lock file and exit. **NEVER remove or edit any lock file manually as it can lead to data corruption**.
* **Starting and stopping VizGEMS** – VizGEMS installs a script that the operating system uses to start VizGEMS when the system boots up and to stop VizGEMS when the system is shutting down. That script is usually called `/etc/init.d/vizgems` but depends on the version of OS used. Each of the components can be individually stopped / started using a script in the corresponding `etc` directory, e.g. `etc/system_control`. Using these scripts does not start or stop VizGEMS immediately. The start action ensures that the VizGEMS cron jobs are allowed to run while the stop action places special files in the filesystem that instruct the cron jobs to terminate. It may take a few minutes for all the jobs to reach a safe state and exit.
* **Data propagation** – VizGEMS handles the transfer of data between all components of an installation, e.g. **SCOPE** to **EMS**, **EMS** to **VIZ**, etc. All these transfers are done using the secure SSH protocol. All transfers are queued; if a file transfer fails, the file remains in the queue and is retried again until it succeeds, or several days go by without success in which case the file is finally deleted.
* **Error reporting** – VizGEMS can be configured to send email notifications when actions fail because of system errors or unexpected situations. To turn this feature on, the `etc/checklogs.info` script for each component must be edited to include a valid email address. Once configured, VizGEMS checks for critical errors every 15 mins, for important but not critical errors every 1 hour, and also emails a daily report of all errors at midnight.

# The SYSTEM Component

**SYSTEM** is the main VizGEMS component. It collects data from all associated **SCOPE** components, processes it and performs all the analytical steps that are enabled (including alarm and statistical correlations) and forwards data to downstream servers.

The **SYSTEM** component is active on **EMS** and **VIZ** servers. Depending on the type of server, the **SYSTEM** component can perform different tasks:

* on **EMS** servers, it performs detailed analysis on incoming alarm and statistical data and augments the incoming data with the results of this analysis. It then forwards this data to **VIZ** servers. **VIZ** servers perform just the basic data ingestion functions. **EMS** servers should not be configured to send alarm and statistical data to other **EMS** servers.
* on **EMS** servers, it optionally controls one or more **SCOPE** components. This involves creating a list of devices to monitor and what to collect from each one. It also monitors the health of these scopes and can initiate failovers.
* on the master **EMS** server, it coordinates the propagation of configuration and inventory information. When a user changes some configuration parameter on any server, this change is sent to the master **EMS** which validates it and pushes it to all of the other servers.

## Data Propagation

A **SYSTEM** component can be configured to propagate alarms, statistics, inventory information, and also configuration files. Typically the recipient of this data are **VIZ** servers but it can also be other applications such as report generators, billing systems, etc.

When setting up propagation paths, care should be taken to not create cycles; if **SYSTEM** A sends its alarm data to **SYSTEM** B, **SYSTEM** B should not send its alarm data to **SYSTEM** A, neither directly nor indirectly.

For configuration data, all systems should be configured to send their data to the master **EMS**. The master **EMS** should be configured to send all configuration data to all the other servers. This does not create a cycle because the two types of transmissions are handled differently. The master system typically receives editing instructions from other systems, such as 'add this record' or 'modify this record'. It performs the edits and then transmits the full file to all the other systems. When adding a new server to an existing VizGEMS installation, the propagation tool can be used on the master system to bring all its files up to date before it goes online, using the `propdata sync` / `reallysync` commands.

A **SYSTEM** can also be configured to email alarm notifications. For alarm emailing, only one **SYSTEM** server in an installation should be configured to actually do the emailing.

## Configuration Management

The VizGEMS configuration manager handles the maintenance of all the files used to control the behavior of the system. When a change is made to any of the files, the configuration manager ensures that the file is updated on all the other servers in the group as described above. The list of files managed by the configuration manager includes the inventory files described in the next section. This section describes the set of files that can be modified through a web interface. Some of these files, like the favorites and preferences files can be edited by any user (each user can edit their own). Other files like the alarm filter file may be edited by users with special permissions.

* business file – this file contains a record for each business unit that is managed by the current VizGEMS system. Business ids along with Customer ids (described below) are the main mechanism for access control for user accounts, ie. each user can be assigned to view one or more business unit / customer pair. Admin users can access all the data.
* customer file – this file contains a record for each customer configured on the current VizGEMS system. Customer ids are different from VizGEMS account ids. The customer id identifies the customer that owns a set of assets that is managed by VizGEMS (e.g. ACME Inc.). A VizGEMS account id identifies a web user of the system. The account id can be associated with a customer (and business) id to allow the user to view data about that customer.
* location file – this file contains a record for each geographic location managed by VizGEMS. One of the fields in this file is the Lat/Long coordinates of the location.
* type file – this file contains records for all known types of devices managed by the system, e.g. 'csw' means 'Cisco Switch', 'app' means 'Application Server'. These types are used to organize the assets in the graphical displays generated by the system.
* threshold file – this file can be used to modify the default behavior of the system for threshold-based alarms. The system has a default set of threshold settings per asset type (i.e. a set for Linux servers, another set for Cisco routers). A user with sufficient priviledges can enter a record that provides a different set of settings for a single asset or set of assets (using a regular expression in the asset id field). The user can raise or lower the threshold settings, or drop all threshold checks.
* profile file - this file is similar to the threshold file, except that it applies to profile-based alarms. VizGEMS builds detailed profiles for all statistics it collects. When the current value of a stat is too far outside the norm, VizGEMS can generate an alarm. A user with sufficient priviledges can enter a record that modifies the normal range for a stat of a single asset or set of assets (using a regular expression in the asset id field) or disables alarming completely.
* alarm filter file – this file contains records that direct the system to modify the default handling of alarms for a specific asset or assets. Each alarm received by VizGEMS is checked against this file. If a match is found (based on the asset name, the text of the alarm, the time of the alarm, and other parameters), then the alarm is modified according to the filter. A common operation is to drop ticketing for an alarm that is being worked on but has not been resolved yet (e.g. a disk is failing and a tech is dispatched to replace it, but this will take a few hours).
* alarm email file – this file contains records that direct the system to send certain alarms as email messages to lists of recipients. Each alarm that makes it through the filter file, is checked against the email file. If a match is found (based on asset name, text, time, etc.) then the alarm is queued for emailing to the specified list of recipients.
* favorites files – these files can be used by users to store queries they find useful and would like to execute multiple times. Any query that a user performs can be turned into a favorites query, to be re-used later on.
* preferences files – these files store the preference settings for each user. Although these files can be accessed from here, there is a more convenient tool that is available off the page menu bar.

## Inventory Management

The VizGEMS inventory can be generated from external data feeds (e.g. from an external database), or edited manually on a **SYSTEM** component. It is recommended that the master **SYSTEM** instance should be used for this. It is possible to have multiple **SYSTEM** components, each controlling a piece of the inventory but in this case there must be no overlap of the inventory pieces.

Whether from external feeds or edited manually, the inventory data must end up in the `view`, `scope`, or `legacy` directories under `~/vizgems/data/system/inv`. The `legacy` directory allows the importing of data in an old VizGEMS format and will be phased out in the future. The `view` directory contains data identifying all the assets, their function and type, and their inter-relationships. The `scope` directory contains data about how to connect to each asset and what types of information to collect from them. The data in these two directories is organized in files by customer id.

For example, for customer CustomerA (customer id: custa) there would be two files: `view/custa-inv.txt` and `scope/ems1-custa-inv.txt`. The ems1 prefix in the scope file is the system id of the managing VizGEMS **SYSTEM** server.

File `view/custa-inv.txt` could contain:

`node|s|site1|name|florham park`  
`node|s|site1|nodename|Florham Park`  
`node|s|site1|groupname|Florham Park`  
`map|s|site1|l|city_florhampark|`  
`map|s|site1|c|custa|`  

`node|g|group1|name|group1`  
`node|g|group1|nodename|Group 1`  
`node|g|group1|groupname|Group 1`  
`map|g|group1|s|site1|`  

`node|o|server1|name|server1`  
`node|o|server1|nodename|Server 1`  
`map|o|server1|b|research||`  
`map|o|server1|c|custa||`  
`map|o|server1|g|group1||`  

`node|o|server2|name|server2`  
`node|o|server2|nodename|Server 2`  
`map|o|server2|b|research||`  
`map|o|server2|c|custa||`  
`map|o|server2|g|group1||`  
`edge|o|server1|o|server2||`  

Node records contain information about the asset itself. Edge records indicate connectivity between this asset and other assets. Map records indicate ownership: in this example, the two servers are owned by custa and are also in group group1. Higher-level assets, such as custa (customer), research (business unit), and city_florhampark (location) are controlled by the configuration manager described previously. Use that tool first to create them before using them in these files.

File `scope/ems1-custa-inv.txt` could contain:

`node|o|server1|scope_ip|135.207.1.2`  
`node|o|server1|scope_systype|linux.i386`  
`node|o|server1|scope_user|Visualizer`  
`node|o|server1|scope_pass|abc123`  
`node|o|server1|scope_snmpcommunity|public`  
`node|o|server1|scope_sysfunc|client`  
`node|o|server1|scope_servicelevel|os`  
`node|o|server2|scope_ip|135.207.1.3`  
`node|o|server2|scope_systype|linux.i386`  
`node|o|server2|scope_user|Visualizer`  
`node|o|server2|scope_pass|abc123`  
`node|o|server2|scope_snmpcommunity|public`  
`node|o|server2|scope_sysfunc|client`  
`node|o|server2|scope_servicelevel|os`  

The fields shown above are the minimum set required for an asset to be monitored and displayed by VizGEMS. Certain asset types may require extra fields to function. It is also possible to include other fields (not needed by VizGEMS itself) that can then be displayed by VizGEMS on some of the pages it generates.

The password and snmp community strings are defined in plain text as shown above. The default mode of operation is to keep them in plain text format both in this directory and in the schedule files sent to the scope servers. The top-level directory (usually `~/vizgems`) is not accessible by other users so this setup may be acceptable in most cases. When more security is required, a configuration option can be set to encrypt these fields and keep them encrypted until the moment they need to be used to communicate with the devices. An additional option for these two fields is to support multiple values. This is useful in environments that implement password rotation.

When files are added or modified in these directories, the `confmgr` tool must be run to make the new inventory data official: `confmgr -importview`, `confmgr -importscope`, etc.

## Data Tables

VizGEMS uses five table types to store its data. There are three tables that store inventory information, one table that stores alarms, and one table that stores statistics. There are multiple instances of these tables.

### Inventory/Node Table

This table contains all the attributes to all the assets in the inventory. VizGEMS treats all types of asset the same way. For example, a router is an asset, but also the customer id of the customer that owns the router is another asset. The level field identifies the type of asset (e.g. customer id, device, etc.). An asset id is not necessarily unique, but the combination of level:id is unique. The key and val fields contain all the attributes of an asset. Some attributes (e.g. name) are required for the asset to appear on the VizGEMS UI. Other attributes (e.g. scope_ip) are required if VizGEMS is to collect data from that asset. Any other attribute specified in this table will be maintained by VizGEMS and will be available for display on the VizGEMS UI (e.g. an alias attribute).

`name inv_node`  
`field level char 4`  
`field id char 64`  
`field key char 64`  
`field val char 128`  

### Inventory/Edge Table

This table contains all the asset-to-asset connectivity information. The key and val fields are seldom used in this table.

`name inv_edge`  
`field level1 char 4`  
`field id1 char 64`  
`field level2 char 4`  
`field id2 char 64`  
`field key char 64`  
`field val char 128`  

### Inventory/Map Table

This table contains all the asset-to-asset ownership information. For example if asset abc123 belongs to customer a1, then there will be a record mapping abc123 to a1. The key and val fields are seldom used in this table.

`name inv_map`  
`field level1 char 4`  
`field id1 char 64`  
`field level2 char 4`  
`field id2 char 64`  
`field key char 64`  
`field val char 128`  

### Alarm Table

This table contains all the alarm records received. Alarms can refer to either a pair of assets or just one asset (the most common case). The timeissued and timecleared fields represent time in UNIX seconds.

`name alarm`  
`field scope char 32`  
`field alarmid char 32`  
`field ccid char 32`  
`field state int`  
`field smode int`  
`field variables char 320`  
`field dateissued char 12`  
`field hourissued char 4`  
`field timecleared int`  
`field timeissued int`  
`field type int`  
`field sortorder int`  
`field pmode int`  
`field level1 char 4`  
`field id1 char 64`  
`field level2 char 4`  
`field id2 char 64`  
`field tmode int`  
`field severity int`  
`field text char 896`  
`field comment char 128`  
`field origmsg char 128`  

### Statistics Table

This table contains all the statistical records received.The timeissued field represents time in UNIX seconds.

`name stat`  
`field scope char 32`  
`field dateissued char 12`  
`field hourissued char 4`  
`field timeissued int`  
`field level char 4`  
`field id char 64`  
`field key char 64`  
`field unit char 8`  
`field frame int`  
`field val float`  
`field label char 40`  

## Scope Management

In a VizGEMS installation, each of the **SCOPE** systems must have a controlling **EMS** system. As mentioned in the Inventory section above, the inventory scope files for the assets managed by an **EMS** will be stored in files prefixed by that **EMS**'s asset id, e.g. `scope/ems1-cust1-inv.txt`. In addition to the list of assets to be managed by an **EMS**, these files must also contain a list of **SCOPE** systems to use to do the monitoring. Scope assets must include some specific records:

`node|o|scopeasset1|scope_sysfunc|scope`  
`node|o|scopeasset1|scope_systype|mainlinux.i386`  
`node|o|scopeasset1|scope_nets|135.0.0.0/8/100000 10.60.0.0/24/1`  
`node|o|scopeasset1|scope_tags|default vmware`  

The scope_sysfunc record must exist for all assets, but for scopes it should be set to scope. The scope_systype record value must match the scope type in the parameter.txt file, which defines how to monitor each of the asset types that VizGEMS knowns about. The scope_nets record includes a space-separated list of the form: network/bits/cost. The network/bits part is the usual way netmasks are specified, e.g. 135.0.0.0/8 means a netmask that uses the first 8 bits only. The cost value indicates how expensive it is for the specific scope to monitor assets in that network.

The scope_tags record is optional. If present, it indicates that this scope can be used either for general asset monitoring (the default tag), or for specific types of assets (the vmware tag). If certain types of assets require software that is installed only on a subset of the available scopes, the tags mechanism can be used to exclude other scopes from the selection process for monitoring an asset that needs this software to communicate. Assets that have such special requirements must have a corresponding scope_needtags record, e.g.

`node|o|asset10|scope_needtags|vmware`  

Finally, if a scope has a scope_tags record that does not include the default tag, that scope will only be used for specific types of data collection and will not be available for monitoring regular assets.

### Scope Selection

When VizGEMS's scope management system finds a new asset to monitor, it first builds a list of scopes that are capable of monitoring the asset. First the IP address of the new asset is checked against the netmasks for each scope. Scopes that cannot access this IP address are ignored. If the new asset has a scope_needtags record, the list of tags in that record are compared with the tags in the scope scope_tags record. If there is no tag in common, the scope is ignored. For each of the remaining scope candidates, the system adds the cost value for the corresponding netmask field to the overall current workload cost for the scope. The scope that has the smallest projected workload value is the one that is picked to monitor the new asset.

### Scope Failover

Unlike other systems, VizGEMS does not require that each of the scopes has a hot-standby scope. Instead, when the controlling **EMS** determines that a scope has stopped communicating with it, it marks that scope as down. It then goes through all the assets currently assigned to that scope and runs the scope selection mechanism, this time excluding the down'ed scope(s). However, the original scope remains associated with that asset, so when that scope comes back online, it will be re-assigned all of its previous workload. This is done to ensure stability in the environment.
