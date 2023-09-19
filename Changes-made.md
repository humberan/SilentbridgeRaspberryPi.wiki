Here is a list of changes made compared to the original project. 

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

Packets sent and received by the hostapd are now sent and received using the bridge interface. Many issues were encountered when using Phy as originally designed in Silentbridge, which I cannot explain. 

### Bait & Switch

The attack now completely destroy the bridge.



 