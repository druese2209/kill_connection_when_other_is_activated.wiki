Create a file for a dispatcher script that will respond to network events and toggle the WLAN on or off accordingly.


`sudo nano /etc/NetworkManager/dispatcher.d/99-wifi-toggle`


***


Paste the following content into the script file:

`#!/bin/bash`

`INTERFACE=`
`ACTION=`

`if [ "$INTERFACE" = "eth0" ] && [ "$ACTION" = "up" ]; then`
    `# LAN connection is up, turn off the WLAN`
    `nmcli radio wifi off`
`elif [ "$INTERFACE" = "eth0" ] && [ "$ACTION" = "down" ]; then`
    `# LAN connection is down, turn on the WLAN`
    `nmcli radio wifi on`
`fi`

Ensure that you adjust the interface name ("eth0" in this case) according to your network configuration.

***

Give execution permissions to the script:

``sudo chmod +x /etc/NetworkManager/dispatcher.d/99-wifi-toggle``

***

Restart the Network Manager service to apply the changes:

`sudo service network-manager restart`


***


Now, the Network Manager Dispatcher should automatically enable WLAN when the LAN connection is disconnected and disable WLAN when a LAN connection is established.

Please note that adjustments may be needed depending on your system configuration and hardware. It's recommended to back up any files you work with.