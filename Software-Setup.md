## Initial Setup - Software

Begin by cloning the __silentbridge__ repo using the following command.

	git clone https://github.com/humberan/SilentbridgeRaspberryPi

Next, run the quick-setup file as shown below to complete the silentbridge setup process. This will install dependencies and compile the project.

	./quick-setup


### Adding Callhome Capabilities

Next, you can configure your device to allow remote access through your side channel interface. Once again, there are many ways of doing this. Perhaps the simplest and most reliable way of achieving this is to use a reverse SSH tunnel to an SSH redirector, as shown in the following diagram.

![redirectorz](https://github.com/humberan/SilentbridgeRaspberryPi/assets/107180355/585be43a-6811-407e-8044-ab9eb50e9af8)


In this configuration, the rogue device initiates a reverse SSH tunnel from the side channel interface to the redirector. The redirector then forwards incoming SSH connections through the reverse tunnel to the rogue device. The following series of blog posts by [Stanislav Sinyagin](https://github.com/ssinyagin) describes how to do this:

- [https://txlab.wordpress.com/2012/01/25/call-home-ssh-scripts/](https://txlab.wordpress.com/2012/01/25/call-home-ssh-scripts/)
- [https://txlab.wordpress.com/2012/03/14/improved-call-home-ssh-scripts/](https://txlab.wordpress.com/2012/03/14/improved-call-home-ssh-scripts/)

Once you've read through the links above to understand how the system works, you can download some automated setup scripts from the following repository, which will get this system working out-of-the-box:

- [https://github.com/s0lst1c3/txlab-ssh-callhome-scripts](https://github.com/s0lst1c3/txlab-ssh-callhome-scripts)

