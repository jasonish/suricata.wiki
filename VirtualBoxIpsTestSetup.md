This document describes setting up a VirtualBox test environment for Suricata IPS modes.  It requires creating 2 VMs on your machine. One VM is the IPS machine with 2 network interfaces, the second is a virtual machine that can only access the internet via the IPS machine. This is done by giving the IPS machine a normal network interface that can access the internet, and a second interface on a host only network.  The client (aka protected) VM only has a host only network interface.

## Virtual Machine: IPS

The first VM will operate as your IPS machine. The first interface can be left as the default (NAT), but bridged to your hosts network interface works fine as well. This first interface will be your EXTERNAL interface.

In the VM Network settings you must also create a second network adapter, this will be the INTERNAL interface:
- Type: Host-only Adapter
- Name: vboxnet0 (choosing another name is probably OK)

For testing I use Fedora or AlmaLinux, but that doesn't matter too much.

## Virtual Machine: Client

The second virtual machine acts as the protected host. This machine should have one network adapter:
- Type: Host-only Adapter
- Name: vboxnet0 (or make sure it has the same name as your IPS VM's host-only apapter)

By using the same host-only adapter in the client VM as the IPS VM, they are effectively on the same network switch. As the client VM only has one network adapter, it will rely on the IPS VM to route or bridge the traffic to the internet.

The client VM can run any operating system you want.

## Testing AF-PACKET

- Use `ip a` to get the names of the network interfaces in your IPS VM.
- Using the 2 network interface names, configure the `af-packet` section of your configuration for `ips` or `tap`. See https://suricata.readthedocs.io/en/suricata-6.0.6/setting-up-ipsinline-for-linux.html#settings-up-ips-at-layer-2 for more information.
- Start Suricata: `suricata --af-packet`

With Suricata running your client VM should now be able to access the internet. You might have to toggle the client VMs network interface on and off to force it to renew its IP address, or wait a few minutes.

## Testing NFQ

The virtual machines are already in a configuration that should enable NFQ IPS testing as well. However, this gets a little more distribution specific these days. Essentially you want to NAT your INTERNAL interface to your EXTERNAL interface, giving it its own IP address range, no different than when creating a Linux home firewall.  Then you can use nfqueue to route traffic to Suricata for inspection. More information on the subject can be found at https://suricata.readthedocs.io/en/suricata-6.0.6/setting-up-ipsinline-for-linux.html#setting-up-ips-with-netfilter.

### Testing NFQ With AlmaLinux 9

TODO!!