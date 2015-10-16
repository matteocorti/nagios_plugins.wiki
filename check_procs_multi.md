# check_procs_multi

`check_procs_multi` is a Nagios plugin similar to check_procs able to
check several processes at once.

see the [INSTALL](https://github.com/matteocorti/nagios_plugins/blob/master/check_procs_multi/INSTALL) file for installation instructions

## Usage

    Usage:
         check_procs_multi --proc name,warning_min,warning_max,critical_min,critical_max
                    [--verbose]
                    [--version|--help]
    
         Mandatory arguments:
          --proc           name,warning_min,warning_max,critical_min,critical_max
                                     process check definition
    
         Options:
          --help,-h,-?               prints the usage
          --version,V                print version number
          --verbose,-v               be more verbose (can be repeated)
    
