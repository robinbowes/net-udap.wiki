To run the shell application:
open a terminal/command window
change directory to the location where the software has been extracted
run the shell application:

scripts/udap_shell.pl

On OSX and on systems with a non-English locale, you will probably have the provide the IP address of the network interface to be used as an additional parameter, ​as explained here, e.g.:

scripts/udap_shell.pl --local-address 192.168.1.5

You should now be in a shell with command completion, command history, etc.

Type help to see what commands are available:

> UDAP> help 
> Type 'help command' for more detailed help on a command.
>   Commands:
>     configure - configure a device
>     discover  - Discover UDAP devices and get their current configuration
>     exit      - Exit configure mode (if configuring a device), otherwise exit application
>     fields    - Display a list of valid device fields
>     help      - prints this screen, or help on 'command'
>     list      - List discovered devices, or a specific information about a device
>     quit      - Exit configure mode (if configuring a device), otherwise exit application
>     reset     - Reset a device
>     save_data - Save data parameters to device(s)
>     save_ip   - Save ip parameters to device(s)
>     set       - Set device parameter(s)

> UDAP> 