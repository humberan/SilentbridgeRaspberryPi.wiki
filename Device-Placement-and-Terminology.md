## Device Placement and Terminology

### EAP & 802.1x

We recommend that users have a basic understanding of how 802.1x and EAP work in order to use this tool effectively. The following terminology will be used in this document:

- Authenticator - The switch that provides access to the internal network. Performs authentication on behalf of the authentication server.
- Authentication Server - The host that runs software that implements RADIUS or some other Authorization, Authentication, and Accounting (AAA) protocol.
- Supplicant - The authorized device that is currently connected to the authenticator. Usually a workstation, printer, etc.

![8021x-overview](https://github.com/humberan/SilentbridgeRaspberryPi/assets/107180355/00887995-ab44-4b88-a6c2-81aefeac4a7c)


The goal of any 802.1x bypass is to be able to connect a rogue device to an authenticated network via the authenticator, in order to interact both passively and dynamically with the network.

### 802.1x Bypass Setup

The goal of any 802.1x bypass is to be able to connect a rogue device to an authenticated network via the authenticator, in order to interact both passively and dynamically with the network.

To do this, we introduce the rogue device directly between the authenticator and the supplicant, as shown in the diagram below. This style of bypass is essentially a Man-In-The-Middle (MITM). The rogue device sits transparently on the wire, providing the attacker with the ability to sniff traffic. 

![bypass-a](https://github.com/humberan/SilentbridgeRaspberryPi/assets/107180355/6e3cb05f-245c-454e-b9e1-3b22e33c96d6)

### Important Terminology used in the project.

The rogue device has at least 2 but most likely 3 interfaces. We call them PHY, UPSTREAM, SIDECHANNEL.

**PHY**: This interface refers to the interface of the rogue device that is linked to the supplicant.

**UPSTREAM**: This is the interface connected to the authenticator.

**SIDECHANNEL**: If used remotely, this interface is the one you'll use to access the Raspberry Pi. 

