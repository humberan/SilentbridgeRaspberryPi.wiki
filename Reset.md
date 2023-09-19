The reset flag has been added to facilitate the use of the toolkit. After executing Rogue gateway and Bait & Switch attacks, you can use --reset to revert all modification to the interfaces and recreate a working passive bridge to let the supplicant reconnect.

The command to use is:

`sudo ./silentbridge --reset --bridge br0 --phy eno1 --upstream eno2`