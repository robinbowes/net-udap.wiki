To run the shell application:
open a terminal/command window
change directory to the location where the software has been extracted
run the shell application:

`scripts/udap_shell.pl`

On OSX and on systems with a non-English locale, you will probably have the provide the IP address of the network interface to be used as an additional parameter, ​as explained here, e.g.:

`scripts/udap_shell.pl --local-address 192.168.1.5`

You should now be in a shell with command completion, command history, etc.

Type **help** to see what commands are available:

* configure - configure a device
* discover  - Discover UDAP devices and get their current configuration
* exit      - Exit configure mode (if configuring a device), otherwise exit application
* fields    - Display a list of valid device fields
* help      - prints this screen, or help on 'command'
* list      - List discovered devices, or a specific information about a device
* quit      - Exit configure mode (if configuring a device), otherwise exit application
* reset     - Reset a device
* save_data - Save data parameters to device(s)
* save_ip   - Save ip parameters to device(s)
* set       - Set device parameter(s)


Type **fields** to list all device fields along with some documentation of the values they can take.
UDAP> fields

             * bridging: Use device as a wireless bridge (not sure about this)
*              hostname: Device hostname (is this set automatically?)
*             interface: 0 - wireless, 1 - wired
*           lan_gateway: IP address of default network gateway, (e.g. 192.168.1.1)
*           lan_ip_mode: 0 - Use static IP details, 1 - use DHCP to discover IP details
*   lan_network_address: IP address of device, (e.g. 192.168.1.10)
*       lan_subnet_mask: Subnet mask of local network, (e.g. 255.255.255.0)
*           primary_dns: IP address of primary DNS server
*         secondary_dns: IP address of secondary DNS server
*        server_address: IP address of currently active server (either Squeezenetwork or local server
* squeezecenter_address: IP address of local Squeezecenter server
*    squeezecenter_name: Name of local Squeezecenter server (???)
*         wireless_SSID: Wireless network name
*      wireless_channel: Wireless channel (used by AdHoc mode???)
*       wireless_keylen: Length of wireless key, (0 - 64-bit, 1 - 128-bit)
*         wireless_mode: 0 - Infrastructure, 1 - Ad Hoc
*    wireless_region_id: 4 - US, 6 - CA, 7 - AU, 13 - FR, 14 - EU, 16 - JP, 21 - TW, 23 - CH
*    wireless_wep_key_0: WEP Key 0
*    wireless_wep_key_1: WEP Key 1
*    wireless_wep_key_2: WEP Key 2
*    wireless_wep_key_3: WEP Key 3
*       wireless_wep_on: 0 - WEP Off, 1 - WEP On
*   wireless_wpa_cipher: 1 - CCMP, 2 - TKIP
*       wireless_wpa_on: 0 - WPA Off, 1 - WPA On
*     wireless_wpa_mode: 1 - WPA, 2 - WPA2
*      wireless_wpa_psk: WPA Public Shared Key

To configure a Squeezebox, first make sure it is init mode (front button flashing slowly red)
Type **discover**, then **configure 1**, set the fields (see example) and then **save_data**.

