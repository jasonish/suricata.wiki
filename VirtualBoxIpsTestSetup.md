## Virtual Machine: IPS

The first VM will operate as your IPS machine. The first interface can be left as the default (NAT), but bridged to your hosts network interface works fine as well. This first interface will be your EXTERNAL interface.

In the VM Network settings you must also create a second network adapter:
- Type: Host-only Adapter
- Name: vboxnet0 (choosing another name is probably OK)

For testing I use Fedora or AlmaLinux, but that doesn't matter too much.

## Virtual Machine: Client

The second virtual machine acts as the protected host. This machine should have one network adapter:
- Type: Host-only Adapter
- Name: vboxnet0 (or make sure it has the same name as your IPS VM's host-only apapter)

By using the same host-only adapter in the client VM as the IPS VM, they are effectively on the same network switch. As the client VM only has one network adapter, it will rely on the IPS VM to route or bridge the traffic to the internet.

The client VM can run any operating system you want.

