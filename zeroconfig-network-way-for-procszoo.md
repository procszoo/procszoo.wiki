We don't consider wireless interfaces at all. For why, pls reference [Bridging with a wireless NIC](https://wiki.debian.org/BridgeNetworkConnections#Bridging_with_a_wireless_NIC) and [Bridging wlan0 to eth0](http://serverfault.com/questions/152363/bridging-wlan0-to-eth0).

Suppose now the _eth0_ is the default route output interface, and the _eth0_ got is address by DHCP. Then we run following command

    sudo ./richard_parker --network veth --bridge br0 --interface eth0

Then _richard\_parker_ will first create the bridge _br0_, down the _eth0_, after that it add the _eth0_ to _br0_, then up _br0_ and _eth0_. After that it will do dhcp for _br0_.

Until now everything sounds good. But _NetworkManager_ will do dhcp for _eth0_ again. That's cause we have two default routes. That's bad enough. 

For *procszoo* normal users, to create a network device and configure network and enable network is not a piece of cake. The good news is if the user has a wired network connection and dhcp is available, we could do a zeroconf network creating and configuring.

1. Install procszoo.
    The *pip* cannot install system package, hence please install [requirements](https://github.com/xning/procszoo#requirements) before continue.

         sudo pip install procszoo

2. Create namespaces

         sudo richard_parker --ns-bind-dir=/tmp/ns

3. This step we need operate the root namespaces, hence open a new terminal and continue in it, remount the /tmp/ns/net to /var/run/netns/net so ip command could operate it.
    Perhaps you curious why we create and operate these dirs. OK, [iproute](https://wiki.linuxfoundation.org/networking/iproute2) need them.

         [ -d /var/run/netns ] | sudo mkdir -p  /var/run/netns
         sudo touch /var/run/netns/ns
         sudo mount --bind /tmp/ns/net /var/run/netns/ns

4. This step still operate in the new terminal. We create a [macvtap](http://virt.kernelnewbies.org/MacVTap) devices and try them. Notice: please replace the name *eth0* by your real network device name.

        sudo ip link add link eth0 name macvtap0 type macvtap
        sudo ip link set dev macvtap0 netns ns

5. Now we return the new namespaces. You can try following command, you will see nothing because we don't up any network device.

         ifconfig

     Now, let's enable network devices. First, check that they are here

         ifconfig -a

    Now, up them

         ip link set lo up
         ip link set macvtap0 up

     You could see them now

         ifconfig

6. The last step, dhcp and config network

         dhclient macvtap0

