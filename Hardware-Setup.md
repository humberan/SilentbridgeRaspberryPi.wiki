## Initial Setup - Device

There are originaly two ways to configure a device to use silentbridge:

- Device Configuration A - Basic Configuration
- Device Configuration B - Advanced Configuration With Mechanical Bypass and Passive Ethernet Tap

Only configuration A will be describded in this wiki, for more details on configuration B check the [original wiki](https://github.com/s0lst1c3/silentbridge/wiki)

### Device Configuration A - Basic Configuration
*Effective against: 802.x-2004, 802.1x-2001*

Silentbridge is a tool for bypassing wired port security. As such, it is meant to be run on a dedicated, purpose-built, leave-behind device that can be run continuously without being shut down. Here, we used a Raspberry Pi 3.

You can either connect to the Raspberry Pi directly using a cable and an ssh connection, or configure a real leave-behind device.

There are many ways to configure a leave-behind device, but for Silentbridge to run correctly, your implementation must have the following features:

- a reliable side channel interface such as an LTE modem 
- the ability to call home to a C2 server (see: [Software Setup](https://github.com/humberan/SilentbridgeRaspberryPi/wiki/Software-Setup))

We document each of these features in the sections that follow. 

Additionally, the leave-behind device must be equipped with the following network interfaces:

- **PHY** —  the interface that is used to connect the device with the supplicant
- **upstream** — the interface that is used to connect the device with the authenticator
- **sidechannel** — The sidechannel interface is used to establish the egress channel.


Your device should implement the configuration shown in the diagram below (although don't worry about the transparent bridge, since this gets implemented in software by silentbridge).

![basic-configuration-2](https://github.com/humberan/SilentbridgeRaspberryPi/assets/107180355/70d525d0-b38f-4a8d-b30a-5fc050f223ae)

### Establishing a Side Channel

Establishing a reliable side channel is absolutely vital for maintaining control of your leave-behind device, since silentbridge is designed to be deployed in hostile network environments where the ability to bypass egress filtering is not a guarantee. Previous tools for bypassing wired port security have relied on DNATing and hidden services to provide the attacker with connectivity to the leave-behind device. While this approach may have made sense at the time, the many drawbacks to this approach no longer make sense in an era in which reliable cellular modems are readily available on the commodity market.

Our recommendation is to establish a side channel using a USB LTE modem, as it should be sufficient in most cases. There are many Linux compatible modems out there, so just pick one that works for your choice of hardware platform. One example for setting up the LTE modem can be found here:

https://trick77.com/setting-up-huawei-e3276-150-4g-lte-usb-modem-ubuntu-server-desktop/

Make sure that you configure your device to acquire an Internet connection on boot using the side channel.

