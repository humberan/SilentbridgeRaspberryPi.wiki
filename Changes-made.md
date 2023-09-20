Here is a list of changes made to the original project. 

This page aims at making it easier to improve and rework on the project later. It also aims at explaining some of the implementation choices I made.

Finally, the change made can probably be reused by others who want to implement Silentbridge on their own devices.

## Requirement.txt

Updated with working version for each library (Mainly an issue for scapy)

## Silentbridge.py

### cert-wizard : 
Modified the bit length of DH key to 2048 bits, as required by OpenSSL.

### Rogue Gateway
Added hostapd-2.6 to the project and applied [hostapd-wpe.patch](https://github.com/OpenSecurityResearch/hostapd-wpe). This version of hostapd-wpe replace the legacy version used in the original project, which did not work. 

Hostapd-wpe now use a fix configuration file located in /tmp/hostapd-wpe.conf. You'll need to modify this file from now on.

Packets sent and received by the hostapd are now sent and received using the bridge interface. Many issues were encountered when using Phy as originally designed in Silentbridge, which I cannot explain (Another way to do it could be to remove the bridge entirely and use interface Phy instead).

### Bait & Switch

The attack now completely destroy the bridge. Only upstream is up with client IP and MAC address.

I'm letting the kernel automatically configure a route to communicate with the subnet. It's the cleaner way I found to make it work, but there's still a function to calculate the subnet using the gateway IP and the Netmask, if the user needs to manually set a route.

### --reset

Added clear_trace function to restore a working passive bridge.




 