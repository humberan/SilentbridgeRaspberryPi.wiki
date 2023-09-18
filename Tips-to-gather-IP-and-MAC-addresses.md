For some attacks you'll need to use either TCPdump or Wireshark to gather some important data.

One way to gather the supplicant's MAC address and IP address is to filter only unicast packets. Either source or destination is the supplicant.

An easy way to get the switch's MAC address is to intercept an EAP authentication exchange between the supplicant and the authenticator.

There's no direct way to get the default gateway's MAC or IP address. Analysing ARP packets proved to be the quickest way to get this information.