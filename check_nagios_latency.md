# check_nagios_latency

`check_nagios_latency` is a Nagios plugin to check the check latency of the nagios server

see the [INSTALL](https://github.com/matteocorti/nagios_plugins/blob/master/check_nagios_latency/INSTALL) file for installation instructions

## Usage

    Usage: check_nagios_latency [-hvV?] -w warning -c critical [-n path] [-f path]
    
       -c         critical threshold
       -f path    nagios config file path
       -h, -?     this help message
       -n path    nagiostats path
       -v         verbose output
       -w         warning threshold
       -V         version
    