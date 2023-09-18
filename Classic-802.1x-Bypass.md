## Classic 802.1x Bypass
_Effective against: 802.1x-2004, 802.1x-2001_

The classic 802.1x bypass is by far the simplest to perform, and is effective against 802.1x-2004 and 802.1x-2001 using either Device Configuration A or Device Configuration B.

### Step 1 - Passive Bypass

Begin by connecting your rogue device between the supplicant and authenticator as depicted on the following figure.

![bypass-a](https://github.com/humberan/SilentbridgeRaspberryPi/assets/107180355/bfbbe4d0-f349-4f1d-9e12-b4e5caaf92c1)


Then, connect to your device using your side channel (see: [Software Setup](https://github.com/s0lst1c3/silentbridge/wiki/Device-Placement)).


Next, use the --create-bridge command to create a simple transparent bridge:

_substitute eno1, eno2, and eno3 for the names of your upstream, PHY, and sidechannel interfaces_

`./silentbridge --create-bridge  --upstream eno1 --phy eno2--sidechannel eno3`

That's it - you've just bypassed port security. You should be able to sniff traffic traveling to and from the supplicant.

### Step 2 - Adding Interaction

Now that we've performed our initial bypass, let's give ourselves the capability to interact with devices on the network.

First, use tcpdump to gather the following data points:
- MAC address of default gateway
- IP address of supplicant
- MAC address of supplicant
- MAC address of switch

One way to gather the supplicant's MAC address and IP address is to filter only unicast packets. Either source or destination is the supplicant.

An easy way to get the switch's MAC address is to intercept an EAP authentication exchange between the supplicant and the authenticator.

There's no direct way to get the default gateway's MAC address. Analysing ARP packets proved to be the quickest way to get this information.

Then, use the --add-interaction flag to add network interaction to your bridge:

_replace the interface names, IPs, and MAC addresses below with the data gathered using tcpdump_

`./silentbridge --add-interaction --gw-mac d0:17:c2:3f:af:e0 --client-ip 192.168.1.81 --upstream eno1 --client-mac 38:60:32:d0:ef:0b --phy eno2 --switch-mac 00:42:5a:87:09:85 --sidechannel eno3`

Congrats - you can now interact with anything on the network except the supplicant.