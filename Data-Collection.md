This section describes how to configure VizGEMS to collect data from a new type of asset, and the actual process by which the collection happens.

# Scope Class

A scope class consists of 2 definition files plus zero or more data collection tools.
The definition files specify what types of data to collect from this class of asset.
The collection tools will be used to collect some of this data.
(There is already an extensive library of collection tools so this may not be always needed).

## The `parameter.txt` file section

Each new scope class must contribute one or more rules to the `parameter.txt` file.
As an example, here are the standard rules for collecting data from a linux server:

`os|mainlinux.i386|mainlinux.i386|ping_loss._main|y|PING:raw?var=loss&count=10&ip=[scope_ip]|%|number|>=100:1:2/2:1/3600:CLEAR:5:2/2||y`  
`os|mainlinux.i386|mainlinux.i386|ping_time._main|y|PING:raw?var=time&count=10&ip=[scope_ip]|ms|number|||`  
`os|mainlinux.i386|mainlinux.i386|ping_loss|y|PING:raw?var=loss&count=10&ip=[[si_ip]]|%|number|>=100:1:2/2:1/3600:CLEAR:5:2/2||y`  
`os|mainlinux.i386|mainlinux.i386|ping_time|y|PING:raw?var=time&count=10&ip=[[si_ip]]|ms|number|||`  
`os|mainlinux.i386|mainlinux.i386|port_avail|y|PORT:raw?port=[[si_port]]&var=port_avail|%|number|=0:1:2/2:1/3600:CLEAR:5:2/2||`  
`os|mainlinux.i386|mainlinux.i386|port_time|y|PORT:raw?port=[[si_port]]&var=port_time|ms|number|||`  
`os|mainlinux.i386|mainlinux.i386|url_avail._main|y|URL:raw?user=[scope_user]&pass=[scope_pass]&url=http://[scope_ip][scope_urlpath]&var=url_avail|%|number|=0:1:2/2:1/3600:CLEAR:5:2/2||`  
`os|mainlinux.i386|mainlinux.i386|url_time._main|y|URL:raw?user=[scope_user]&pass=[scope_pass]&url=http://[scope_ip][scope_urlpath]&var=url_time|ms|number|||`  
`os|mainlinux.i386|mainlinux.i386|cpu_sys._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=cpu_sys&inst=_total&file=stat|%|number|||`  
`os|mainlinux.i386|mainlinux.i386|cpu_used._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=cpu_used&inst=_total&file=stat|%|number||VR:i:5:n::SIGMA:i:6:n::1:6:6:1:3600:CLEAR:5:6:6|y`  
`os|mainlinux.i386|mainlinux.i386|cpu_usr._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=cpu_usr&inst=_total&file=stat|%|number|||`  
`os|mainlinux.i386|mainlinux.i386|cpu_wait._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=cpu_wait&inst=_total&file=stat|%|number|||`  
`os|mainlinux.i386|mainlinux.i386|fs_used|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=maindf&var=fs_used&inst=[[si_fs]]|GB|number|>=95%:2:2/3:1/3600:>=90%:4:2/3:1/3600:CLEAR:5:3/3|VR:n::n::SIGMA:i:6:n::1:6:6:1:3600:CLEAR:5:6:6|`  
`os|mainlinux.i386|mainlinux.i386|memory_used._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainfree&var=memory_used&inst=_total|MB|number|>=95%:2:6/6:1/3600:>=90%:4:6/6:1/3600:CLEAR:5:6/6|VR:i:512:n::SIGMA:i:6:n::1:6:6:1:3600:CLEAR:5:6:6|y`  
`os|mainlinux.i386|mainlinux.i386|os_loadavg._main|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_loadavg&file=loadavg&inst=5||number|||`  
`os|mainlinux.i386|mainlinux.i386|os_nproc._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=maintop&var=os_nproc&inst=_total||number|||`  
`os|mainlinux.i386|mainlinux.i386|os_nthread._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_nthread&inst=_total&file=loadavg||number|||`  
`os|mainlinux.i386|mainlinux.i386|os_nuser._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainuptime&var=os_nuser&inst=_total||number|||`  
`os|mainlinux.i386|mainlinux.i386|os_pagein._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_pagein&inst=_total&file=vmstat|KB|counter|||`  
`os|mainlinux.i386|mainlinux.i386|os_pageout._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_pageout&inst=_total&file=vmstat|KB|counter|||`  
`os|mainlinux.i386|mainlinux.i386|os_runqueue._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_runqueue&inst=_total&file=stat||number|||`  
`os|mainlinux.i386|mainlinux.i386|os_swapin._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_swapin&inst=_total&file=vmstat|KB|counter|||`  
`os|mainlinux.i386|mainlinux.i386|os_swapout._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainproc&var=os_swapout&inst=_total&file=vmstat|KB|counter|||`  
`os|mainlinux.i386|mainlinux.i386|proc_topcpu.1|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=maintop&var=proc_topcpu&inst=1&exclude=*:top|%|number|||`  
`os|mainlinux.i386|mainlinux.i386|swap_used._total|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainfree&var=swap_used&inst=_total|MB|number|>=98%:2:4/4:1/3600:>=95%:4:4/4:1/3600:CLEAR:5:4/4||y`  
`os|mainlinux.i386|mainlinux.i386|tcpip_inerrpkt|n|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainnetstat&var=tcpip_inerrpkt&inst=[[si_iface]]|pkts|counter|>5:1:2/2:1/3600:CLEAR:5:2/2||`  
`os|mainlinux.i386|mainlinux.i386|tcpip_inpkt|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainnetstat&var=tcpip_inpkt&inst=[[si_iface]]|pkts|counter|||`  
`os|mainlinux.i386|mainlinux.i386|tcpip_outerrpkt|n|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainnetstat&var=tcpip_outerrpkt&inst=[[si_iface]]|pkts|counter|>5:1:2/2:1/3600:CLEAR:5:2/2||`  
`os|mainlinux.i386|mainlinux.i386|tcpip_outpkt|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainnetstat&var=tcpip_outpkt&inst=[[si_iface]]|pkts|counter|||`  
`os|mainlinux.i386|mainlinux.i386|sensor_temp|y|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=mainmegacli&var=sensor_temp&inst=[[!si_hwname]]|F|number|||`  
`os|mainlinux.i386|mainlinux.i386|log|n|SSH:cooked?user=[scope_user]&pass=[scope_pass]&tool=maintail&file=[[scope_log]]&var=log&inst=[[scope_log]]||number|CLEAR:5:2/2||`  
`os|mainlinux.i386|mainlinux.i386|collection|n|NOOP:none|%|number|>=50:2:3/3:1/3600:>0:4:3/3:1/3600:CLEAR:5:3/3||`  

Each line contains 11 fields, separated by vertical bars.

**Field 1 - Service Level.**
Service levels are used to indicate the level of monitoring required. Most classes are defined for the 'os' level, which monitors all the operating system parameters.

**Field 2 - System Type.**
Specifies the type of system (linux in this case).
Fields 1 & 2 are the unique id for a specific scope class.
(The naming convention is that scope classes shipped with the core package start with 'main').

**Field 3 - Scope Type.**
Specifies the type of scope manager that is capable of implementing this rule.
In this case the scope manager type is itself also linux.

**Field 4 - Metric ID.**
This field holds either a complete metric ID, or the prefix of an ID.
For example, the first rule defines how to collect the primary ping packet loss metric (rule 3 does it for secondary IP addresses).
It specifies the complete ID: `ping_loss._main`.
The 5th rule defines how to collect port availability data.
In this case `port_avail` is the prefix of the ID.
This rule will expand to zero or more entries, one for each of the ports specified in the inventory using the si_port key prefix.
For example, if the inventory has the entry: node|o|abc123|si_port80|80, an entry will be generated for collecting `port_avail.80`.
See the description for Field 6 about how this is implemented.

**Field 5 - Reporting Flag.**

Typically this flag is 'y' to indicate that this metric or metrics should be reported back and added to the statistics tables.
There are at least a couple scenarios where it should be 'n': 1. the statistics is collected to be used by another rule to calculate something else, and 2. the statistic is collected just to check its value and generate an alarm if it exceeds some specified thresholds.

**Field 6 - The Implementation URI.**

This field describes how to collect the current metric.
It is structured like a URI although no HTTP protocol is involved in its implementation.
It consists of three sections: protocol, mode, parameters.

The protocol indicates the communication protocol to use.
Common values include SSH, SNMP, PING, etc.
Two special values are NOOP (ie. no protocol, no-op), and CALC (no protocol, it just does arithmetic on values collected by other rules - see comments for field 5).

The mode specifies the mode to use the protocol in.
typical values include 'raw' and 'cooked'.
Mode 'raw' indicates to run one single command.
For example, SNMP:raw means to run a single snmpget of the OID specified in the parameter section.
Mode 'cooked' usually means to run a script that uses the protocol but may make multiple calls to it.
As a note, SSH also has mode 'embedded', to deal with devices, like the consoles of network switches, that use SSH to communicate but do not have a standard UNIX shell behind it.

The parameter section (everything after the '?' character) is formatted as key=value pairs separated by '&' characters.
When the value component is enclosed in single or double brackets ('[...]', or '[[...]]') it directs the system to look up the contents of the bracketed field in the inventory.
For single brackets, the contents of the field is looked up as the complete key of a record.
For example, `[scope_ip]` will look for a record where the key is exactly `scope_ip`.
The value of that record will then be substituted in place of the bracketed key.
For double brackets, the contents are looked up as prefixes of keys.
For example, `[[si_ip]]` will match records with keys starting with `si_ip`, e.g. `si_ip0`, `si_ip1`, etc.
The current rule will be instantiated separately for the value of each of the matching records.
The most common use of this is to have the inventory discovery tool auto-generate such inventory records based on the resources on the monitored device.

The double bracket syntax has some variations:  
[[!prefix]] - use the suffix of the key instead of the value of the record with that key.
For the si_ip example above, it'll substitute '0', '1', etc. instead of the actual IP addresses.  
[[prefix!string]] - use the string portion instead of the value of the record with that key prefix.  
[[prefix!X!alt_prefix]] - for each matching prefix, look for a record with the alt_prefix and the same suffix.

**Field 7 - Units.**

Specifies the units of this metric, e.g.GB, ms, etc.
These units can be different from what the corresponding collection tool generates.
If both the collected unit and this unit are known, the system will convert from the collected unit to the one specified here.

**Field 8 - Metric Type.**

Possible values are 'number' and 'counter'.
For counters, the system keeps the previous value and reports the difference between current and previous values.

**Fields 9 and 10 - Alarm Specifications.**

Fields 9 and 10 specify optional alarm specifications.
When present, these specifications apply to all assets of this class.
Users can override this for specific assets using the configuration manager interface.
Field 9 contains the threshold alarm specification which Field 10 contains the profile alarm spec.

**Field 11 - The Essential Metric Flag.**

When this field is set to 'y', this metric, for this class of asset, is considered essential.
The VizGEMS User Interface has a feature to display just essential statistics, instead of all the statistics.
For example, CPU and memory utilization could be marked as essential but Run Queue length might not.

## The `statlist.txt` file section

Each new scope class needs to register all of the metrics that it collects by defining them in the `statlist.txt` file.
This is a global name space, so when designing a new scope class, it's important to use metric names that are either already in this name space, or not there at all.
Changing an attribute of an existing metric is not allowed.

Here are some example records:

`cpu_used|CPU Used (All)|CPU Used (%s)|avg|100.0|si_cpudescr`  
`memory_used|Used Memory|Used Memory|avg|y|si_memorydescr`  

**Field 1 - Metric Name or Prefix.**

This corresponds to the metric name or prefix in the `parameter.txt` file.

**Fields 2 and 3 - Main / Individual Labels.**

This is the label used for the metric that represents the main or summary instance.
For example, the metric cpu_used._total represents the overall cpu utilization, so its label would be CPU Used (All). For the cpu utilization of each individual cpu, the second label would be used, with the %s string replaced with the ID of the cpu, e.g. CPU Used (10).
These labels appear anywhere a metric is shown (e.g. selection lists).
However, on statistics tables and charts, if the data collection tools generated a label along with the statistic, that label will be used instead.

**Field 4 - Aggregation Function.**

This field specifies what function to use when grouping multiple metric values into one.

This field can be empty, or have the form: `<fun> | <aggr. fun>:<group fun>`.
The function can be 'avg', 'sum', 'min', and 'max'.

In the `<fun> | <aggr. fun>:<group fun>` form, the aggregation and grouping functions can be specified separately.
The first one is used when grouping metric values by time, e.g. grouping all the 5-min values in an hour into a single value for the entire hour.
The second one is used when grouping metric values across assets, e.g. when grouping the cpu utilization values of the 10 individual web servers into a single metric representing the cpu utilization of the entire web farm.

When a single function is specified, it applies to both types of grouping.

When the field is empty, the average function is used.

**Field 5 - Capacity Information.**

This field indicates whether this metric has a capacity, e.g. a maximum value.
The field can be 'n', 'y', or a specific number.
When it is a specific number, this is the maximum value for that metric.
This is useful for e.g. percentage values where 100.0 is the maximum.
When it is 'y', the system will look for an inventory record that contains the maximum value.
It does this using the naming convention rules.

**Field 6 - Label field prefixes.**

This field is optional.
It can indicate a space-separated list of key prefixes to search for, for displaying a human-readable name for metric ids.
Usually the value of the metric instance is descriptive enough so this is not needed most of the time.

## Metric Naming Scheme

Metrics in VizGEMS have the form: `<metric class>`**_**`<metric type>`**.**`<metric instance>`.

Examples: `cpu_used.10`, `memory_used._total`, `tcpip_inbw.1`.

Although VizGEMS will still handle statistics that don't adhere to this naming scheme, some of the functionality will not be applicable to these metrics.
For example, the system can look for the capacity limit (maximum value) of a metric by looking up a key in the inventory, where the key is constructed using this naming scheme. To find the size of memory on a server, the system starts with the metric name, e.g. `memory_used._total`, and prepends `si_sz_` to it, then looks up a record with the key: `si_sz_memory_used._total` in the inventory.

## Authentication

Authentication against the devices to monitor is handled by each individual protocol.
Some like PING and PORT do not do any authentication since the operations they perform does not require it.
The SNMP protocol uses the SNMP community mechanism, or the new SNMP-V3 authentication mechanisms.
The rest of the protocols generally require an account and password.
The data collection mechanism supports storing these information encrypted.
Also, in environments where passwords are rotated on a regular basis, the collection mechanism allows specifying a list of passwords per monitored asset.
The system goes through the list until one works, it then remembers that password until it stops working, and then it goes through the list again.

## The Collection Protocols

Each of the collection protocols (SSH, SNMP) have one or more modes of use.
Some, like the PING and PORT protocols are simple, you just supply some parameters and they do the rest.
Others, like SSH, require more setup, including providing pieces of software to perform some of the work.
Such scripts should be placed in the `sw/scopes` directory tree, under the corresponding protocol subdirectory.

This section describes all the official protocols and their mode of use.
The parameters listed in each protocol section are the minimum parameters required.
Individual classes may specify and use extra parameters.

**EXEC** - This protocol enables the execution of code on the data collection server itself. The mode field of the URI must be the suffix of the script to run. For example `EXEC:mainhadoop?...` will execute the script `vg_exec_cmd_mainhadoop`.

Parameters:

`user`, `pass` - Used for authentication. They can be set to the empty string if authentication is not needed.

**PING** - This protocol sends the specified number of ping packets to a target and reports the packet loss and latency results. It can handle IPv4 and IPv6 addresses.

Parameters:

`count` - the number of packets to send.

`interval` - the interval in seconds between packets.

`timeout` - the timeout in seconds to wait for a response for each packet.

`ip` - an alternate IP address. The default is to use the main IP address of the asset.


**PORT** - This protocol will connect to the specified IP / port combination and report latency and success ratio.

Parameters:

`port` - the port to connect to.

`timeout` - the timeout in seconds to wait for a response.

**SNMP** - This protocol can either send a single OID SNMP request (raw mode) or run a script that invokes a sequence of OID requests (cooked mode) and reports the results. VizGEMS provides an SNMP compiler that compiles a sequence of OID tree-walks into a pipe delimited set of values. See the discussion below. The community string parameter of the URI must contain the actual community string (for versions 1,2), or the complete string of authentication options for version 3 (-A, -t, etc.).

Parameters:

`var` - when the mode is 'raw', this is the OID to collect. In cooked mode this is the instance of the metric to collect, e.g. the ifIndex of a port.

`helper` - in cooked mode this is the suffix of the tool to use. For example if `helper=ciscoiface`, the tool will invoke the script `vg_snmp_cmd_ciscoiface`.

`port` - the port of the remote SNMP server, if different from the standard.

`version` - the SNMP version to use: 1, 2c, 3.

`timeout` - the timeout in seconds to wait for a response.

`retries` - number of retry attempts.

`community` - the actual community strings for versions 1 and 2c, or the set of authentication options for version 3.

`func` - for mode 'raw' the function to use to combine multiple values when the OID specified is not a leaf id so instead all the children of that OID are returns. Possible values are 'sum', 'avg', 'min', 'max', 'first', 'last'.

`unit` - for mode 'raw' the units of the metric.

`label` - for mode 'raw' the label to attach to the metric.

**SSH** - This protocol can execute one or more commands on a remote system over SSH. It has three modes. In raw mode, one of the parameters is a command to run on the remote system. This command is expected to return data in the standard collection format. In cooked mode, one of the parameters is a shell script that includes several functions that are executed to send commands to the report system and parse the results. This is the most common use and the most efficient, because it can package all the work in a single SSH session. Finally, in mode embedded, one of the parameters is also a shell script but this script actually invokes ssh for each command to run. This is to be used for systems that use SSH to communicate but are not UNIX systems where multiple commands can be executed in a single SSH session. For example, switch consoles usually work like this. This protocol uses the `user` / `pass` fields in the URI to authenticate. The `pass` field can be the actual password, or the string: `sshkey=` followed by the secret SSH key to use, all in one single line.

Parameters:

`var`, `inst` - the metric prefix and suffix.

`path` - for mode 'raw', the full path of a tool on the remote server to run to generate the data.

`tool` - for modes 'cooked' and 'embedded', the suffix of the tool to use. For example if `tool=df`, the tool will invoke the script `vg_ssh_fun_df`.

`port` - the port of the remote SSH server, if different from the standard.

`timeout` - the timeout in seconds to wait for a response.

`user`, `pass` - the user and password to use for authentication. As discussed above the password can also be the private piece of an SSH key.

**TELNET** - This protocol is similar to the SSH protocol except that it uses TELNET to communicate. Since TELNET is not secure, this protocol is only used for legacy devices.

Parameters:

`var` - the metric id.

`tool` - the suffix of the tool to use. For example if `tool=df`, the tool will invoke the script `vg_telnet_cmd_df`.

`port` - the port of the remote TELNET server, if different from the standard.

`user`, `pass` - the user and password to use for authentication.

**URL** - This protocol tries to connect to the specified URL and reports success or failure and latency.

Parameters:

`url` - the URL to get.

`proxy` - the proxy server to use.

`var` - the metric id.

`user`, `pass` - the user and password for sites that require user / pass authentication.

`timeout` - the timeout in seconds to wait for a response.

`option` - a set of options, right now only `ipv4` and `ipv6` are recognized.

`header` - a header attribute to attach.

`success`, `failure` - optional - each parameter may contain a string. If that string is found in the web page that's collected, the collection is marked as success or failure. The default is that if the collection tool returns a success code, the operation is successful.

**WMI** - This protocol uses the Microsoft WMI protocol to collect data from Windows servers. It uses the WMI naming scheme to specify which data to collect. It has 2 modes 'raw' and 'log'. In mode 'raw', it collects raw performance metrics (e.g. cpu usage). In mode 'log' it extracts new records from the specified Windows Event Log.

Parameters:

`var` - the metric id.

`timeout` - the timeout in seconds to wait for a response.

`user, pass` - the user and password for authentication.

`unit`, `mt`, `except`, `label` - for mode 'raw', the unit, metric type, a regular expression of instances to filter out, and a label to attach to the metric.

`file`, `source`, `etype` - for mode 'log', the event log name (e.g. System), a colon separated list of event sources to include (e.g. `source=Server Administrator:iANSMiniport:Foundation Agents`), and the event types to include.

**CALC** - This is not a communication protocol. It's a mechanism to generate stats through calculations based on other stats. For example, if a system can report total memory and free memory but not used memory, one of the other protocols can be used to collect the total / free numbers and a CALC rule will calculate the used memory as total - free.

Parameters:

`val` - the calculation expression. Metrics collected by other rules can be referred to in '{}', e.g. `val={memory_total._total}-{memory_free._total}`

`unit` - the units of this metric.

`label` - the label to attach to this metric.
