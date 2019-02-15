## Quick start
1. Download dockrouter.gns3a from the repository.
1. In GNS3, go in File, Import appliance and select the file you just downloaded.
1. Go through the Wizard using the default values.
1. Add the device on the network diagram, GNS3 will pull the Docker image.
1. You can now edit the network configuration using right click, edit config; on the device.

## Concept
Dockrouter aims to create as lightweight of an export as possible. To keep complexity at a minimum, no other volume than the default /etc/network are mounted.  If a configuration is located in the disabled subfolder, the service will be stopped, if it is moved back in the parent folder, the service will start.  If a configuration file is edited, the service is either reloaded or restarted.

This appliance is not secure by design, thus, there is no login or password and the VPN certificate authority is built upon well known keys to be compatible between Docker rebuilds.  Keys and certificates are not stored in the configuration directory as they add 500KB of data to the resulting ZIP/gns3project file.

Updates to the appliance will try to keep compatibility with versions, if I break compatibility, I will release a new major version of the container.

## Usage
The dockrouter item can be added to your network diagram like any other device.  It will start with no service running and no interface setup.  The easiest way to setup interfaces is to use GNS3 network configuration menu (right click, edit config) which will bring up a Debian ifupdown network configuration file.

Simply connecting eth0 to a NAT cloud and uncommenting `auto eth0` and `iface eth0 inet dhcp` will setup a DHCP on eth0 on boot.  You have to use full paths in pre-up/up/down/post-down stanzas, otherwise, busybox internal commands will be used first.

To start a service, right click on the dock router, select Show in file manager, navigate to etc/network/disabled, edit a configuration file then paste it in the parent folder.  The service will start and show logs on the main console.

If you need to stop the logging and get a shell, you can press ENTER on the console. If you need another terminal, right click on the Dockrouter and select Auxiliary console.

## Contributions
The project is built as a big monolithic Docker container with all the service I currently need.  One feature I might consider adding is the possibility to build a custom image with toggles for the services inside, but right now, having a all-in-one appliance is much easier to use.

## Basic commands
The service manager in this Docker is runsvdir/runsv/sv, to start/stop/get status of running services, use the sv command. Services are listed in /etc/service/.  Example usage: sv start bird4
Since this is a Ubuntu system, most other commands will be the same.
