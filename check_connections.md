# check_connections

`check_connections` is a Nagios plugin to check the number of TCP connections

see the [INSTALL](https://github.com/matteocorti/nagios_plugins/blob/master/check_connections/INSTALL) file for installation instructions

## Usage

    check_connections 2.1.1
    
    This nagios plugin is free software, and comes with ABSOLUTELY NO WARRANTY. 
    It may be used, redistributed and/or modified under the terms of the GNU 
    General Public Licence (see http://www.fsf.org/licensing/licenses/gpl.txt).
    
    monitors the number open TCP connections
    
    Usage: check_connections [--help] [--verbose] [--version] [--timeout t]
    
     -?, --usage
       Print usage information
     -h, --help
       Print detailed help screen
     -V, --version
       Print version information
     --extra-opts=[<section>[@<config_file>]]
       Section and/or config_file from which to load extra options (may repeat)
     -c, --critical=INTEGER
       connection limit for a critical warning
     -w, --warning=INTEGER
       connection limit for a warning
     --netstat=STRING
       path of the netstat utility
     -t, --timeout=INTEGER
       Seconds before plugin times out (default: 15)
     -v, --verbose
       Show details for command-line debugging (can repeat up to 3 times)
    
