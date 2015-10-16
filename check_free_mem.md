# check_free_mem

`check_free_mem` is a Nagios plugin that checks the amount of free real memory on a Linux system

see the [INSTALL](https://github.com/matteocorti/nagios_plugins/blob/master/check_free_mem/INSTALL) file for installation instructions

## Usage
    
    check_free_mem --critical=critical --warning=warning
               [--swap]
               [--verbose]
               [--version|--help]
    
    Mandatory arguments:
     --critical,-c   critical   specify the minumal percentage free memory
     --warning,-w    warning    specify warning threshold for the percentage of free memory
    
    Options:
     --swap,-s                  process also swap
     --version,V                print version number
     --verbose,-v               be more verbose (can be repeated)
