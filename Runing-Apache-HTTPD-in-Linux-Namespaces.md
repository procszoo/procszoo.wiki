The better way to learn how to use the Linux namespcaes is to try it by youself. Here we will show you how to run 3 apache HTTPD instances in a Fedora 24 VMs. The VM has 2 CPUs, 2G memory, and 40G disc.

1. Because we will run a HTTPD instance in the VM (here we are in the root namespace), and then we create 2 new namespaces and run HTTPD instances in them. Hence finally we will have 3 namespaces to operate: the root one and the 2 new ones. And hence we need open 3 terminals.  To distinguish the terminals, we name them as "root-ns", "new-ns1", and "new-ns2".

2. The VM supervisor is [kvm](http://www.linux-kvm.org), and we assign IPs by *kvm*'s internel DHCP server. At beginning, we have

     >      [nerd@localhost ~]$ # in root-ns
     >      [nerd@localhost ~]$ ifconfig
     >      ens3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
     >              inet 192.168.122.107  netmask 255.255.255.0  broadcast 192.168.122.255
     >              inet6 fe80::c6ba:7786:ad09:394f  prefixlen 64  scopeid 0x20<link>
     >              ether 52:54:00:94:f7:da  txqueuelen 1000  (Ethernet)
     >              RX packets 150  bytes 18982 (18.5 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 170  bytes 20491 (20.0 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >
     >      lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
     >              inet 127.0.0.1  netmask 255.0.0.0
     >              inet6 ::1  prefixlen 128  scopeid 0x10<host>
     >              loop  txqueuelen 1  (Local Loopback)
     >              RX packets 32  bytes 2784 (2.7 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 32  bytes 2784 (2.7 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      [nerd@localhost ~]$

3. We create a bridge hence the network cards in the new net namespace could get their IP addresses by DHCP. We can do this by GUI. Please reference [Configure Network Bridging Using a GUI](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Networking_Guide/sec-Configure_Network_Bridging_Using_a_GUI.html). Then, **reboot** the VM. After reboot, you will see that the *bridge* that we create

     >      [nerd@localhost ~]$ # in root-ns
     >      [nerd@localhost ~]$ ifconfig
     >      bridge0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
     >              inet 192.168.122.107  netmask 255.255.255.0  broadcast 192.168.122.255
     >              inet6 fe80::819e:8732:dbd8:6d49  prefixlen 64  scopeid 0x20<link>
     >              ether 26:4a:e4:ce:66:f5  txqueuelen 1000  (Ethernet)
     >              RX packets 2890  bytes 266844 (260.5 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 918  bytes 97901 (95.6 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      ens3: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
     >              ether 52:54:00:94:f7:da  txqueuelen 1000  (Ethernet)
     >              RX packets 2885  bytes 304986 (297.8 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 861  bytes 94548 (92.3 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     > 
     >      lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
     >              inet 127.0.0.1  netmask 255.0.0.0
     >              inet6 ::1  prefixlen 128  scopeid 0x10<host>
     >              loop  txqueuelen 1  (Local Loopback)
     >              RX packets 32  bytes 2784 (2.7 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 32  bytes 2784 (2.7 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      nerd@localhost ~]$ sudo brctl show
     >      bridge name	bridge id		STP enabled	interfaces
     >      bridge0		8000.52540094f7da	yes		ens3
     >      [nerd@localhost ~]$


4. Create *veth* pairs for the 2 new namepaces and add them to the bridge

     >      [nerd@localhost ~]$ # in root-ns
     >      [nerd@localhost ~]$ sudo ip link add veth10 type veth peer name veth11
     >      [nerd@localhost ~]$ sudo ip link add veth20 type veth peer name veth21
     >      [nerd@localhost ~]$ sudo ip link set veth10 up
     >      [nerd@localhost ~]$ sudo ip link set veth20 up
     >      [nerd@localhost ~]$ sudo brctl addif bridge0 veth10
     >      [nerd@localhost ~]$ sudo brctl addif bridge0 veth20
     >      [nerd@localhost ~]$ sudo brctl show
     >      bridge name	bridge id		STP enabled	interfaces
     >      bridge0	8000.264ae4ce66f5	yes	        ens3
     >      							veth10
     >      							veth20
     >      [nerd@localhost ~]$ 

5. Install and config httpd for root namespaces

     >      [nerd@localhost ~]$ # in root-ns
     >      [nerd@localhost ~]$ sudo dnf -y install httpd
     >        ... ...
     >      [nerd@localhost ~]$ echo 'root-ns' > /tmp/index.html
     >      [nerd@localhost ~]$ sudo mv /tmp/index.html /var/www/html
     >      [nerd@localhost ~]$ sudo chown apache.apache /var/www/html
     >      [nerd@localhost ~]$ sudo httpd


6. Clone and config *procszoo*

     >      [nerd@localhost ~]$ # in root-ns
     >      [nerd@localhost ~]$ cd /tmp
     >      [nerd@localhost tmp]$ git clone https://github.com/xning/procszoo.git
     >      Cloning into 'procszoo'...
     >      remote: Counting objects: 307, done.
     >      remote: Compressing objects: 100% (135/135), done.
     >      remote: Total 307 (delta 142), reused 299 (delta 134), pack-reused 0
     >      Receiving objects: 100% (307/307), 92.77 KiB | 127.00 KiB/s, done.
     >      Resolving deltas: 100% (142/142), done.
     >      Checking connectivity... done.
     >      [nerd@localhost tmp]$ cd procszoo/
     >      [nerd@localhost procszoo]$ make clean && make
     >      rm -f configure procszoo/syscall_*.py
     >      find . -name "*.pyc" | xargs rm -f
     >      find . -name "*~" | xargs rm -f	
     >      rm -rf autom4te.cache config.log config.status
     >      [ -e configure ] && autoreconf || autoconf
     >      ./configure
     >      checking for ... no
     >      checking for gcc... gcc
     >      checking whether the C compiler works... yes
     >      checking for C compiler default output file name... a.out
     >      checking for suffix of executables... 
     >      checking whether we are cross compiling... no
     >      checking for suffix of object files... o
     >      checking whether we are using the GNU C compiler... yes
     >      checking whether gcc accepts -g... yes
     >      checking for gcc option to accept ISO C89... none needed
     >      checking how to run the C preprocessor... gcc -E
     >      checking for grep that handles long lines and -e... /usr/bin/grep
     >      checking for egrep... /usr/bin/grep -E
     >      checking for ANSI C header files... yes
     >      checking for sys/types.h... yes
     >      checking for sys/stat.h... yes
     >      checking for stdlib.h... yes
     >      checking for string.h... yes
     >      checking for memory.h... yes
     >      checking for strings.h... yes
     >      checking for inttypes.h... yes
     >      checking for stdint.h... yes
     >      checking for unistd.h... yes
     >      checking syscall.h usability... yes
     >      checking syscall.h presence... yes
     >      checking for syscall.h... yes
     >      checking '__NR_pivot_root' value... 155
     >      checking '__NR_setns' value... 308
     >      configure: creating ./config.status
     >      config.status: creating procszoo/syscall_pivot_root_number.py
     >      config.status: creating procszoo/syscall_setns_number.py
     >      [nerd@localhost procszoo]$

7. Create HTTPD dirs for the new namespaces

     >      [nerd@localhost procszoo]$ # in root-ns
     >      [nerd@localhost procszoo]$ for i in 1 2;do
     >      >    mkdir -p /tmp/www/new-ns${i}
     >      >    cd /tmp/www/new-ns${i}
     >      >    mkdir www run logs
     >      >    mkdir www/cgi-bin www/html
     >      >    echo "new-ns${i}" > www/html/index.html
     >      > done
     >      [nerd@localhost new-ns2]$

8. Create 1st namespaces

     >      [nerd@localhost ~]$ # new-ns1
     >      [nerd@localhost ~]$ cd /tmp/procszoo/bin
     >      [nerd@localhost bin]$ www_uid=$(grep apache /etc/passwd | cut -d ':' -f 3)
     >      [nerd@localhost bin]$ www_gid=$(grep apache /etc/group | cut -d ':' -f 3)
     >      [nerd@localhost bin]$ my_uid=$(id -u)
     >      [nerd@localhost bin]$ my_gid=$(id -g)
     >      [nerd@localhost bin]$ sudo ./richard_parker --ns_bind_dir /tmp/ns1 --user-map "${www_uid} ${my_uid} 1" --group-map "${www_gid} ${my_gid} 1"
     >      [root@localhost bin]# ip link set lo up
     >      [root@localhost bin]# 

9. Create 2nd namespaces

     >      [nerd@localhost ~]$ # new-ns2
     >      [nerd@localhost ~]$ cd /tmp/procszoo/bin
     >      [nerd@localhost bin]$ www_uid=$(grep apache /etc/passwd | cut -d ':' -f 3)
     >      [nerd@localhost bin]$ www_gid=$(grep apache /etc/group | cut -d ':' -f 3)
     >      [nerd@localhost bin]$ my_uid=$(id -u)
     >      [nerd@localhost bin]$ my_gid=$(id -g)
     >      [nerd@localhost bin]$ sudo ./richard_parker --ns_bind_dir /tmp/ns2 --user-map "${www_uid} ${my_uid} 1" --group-map "${www_gid} ${my_gid} 1"
     >      [root@localhost bin]# ip link set lo up
     >      [root@localhost bin]#

10. Add network devices to the new namespaces

     >      [nerd@localhost ~]$ # root-ns
     >      [nerd@localhost ~]$ [ -d /var/run/netns ] | sudo mkdir -p  /var/run/netns
     >      [nerd@localhost ~]$ for i in 1 2;do
     >      >     sudo touch /var/run/netns/netns${i}
     >      >     sudo mount --bind /tmp/ns${i}/net /var/run/netns/netns${i}
     >      >     sudo ip link set dev veth${i}1 netns netns${i}
     >      > done
     >      [nerd@localhost ~]$ ip netns
     >      netns1 (id: 1)
     >      netns2 (id: 0)
     >      [nerd@localhost ~]$ 

12. Enable network for 1st namespaces and config HTTPD

     >      [root@localhost bin]# # new-ns1
     >      [root@localhost bin]# ip link set veth11 up
     >      [root@localhost bin]# dhclient veth11
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns1/logs /etc/httpd/logs
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns1/run /etc/httpd/run
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns1/www /var/www
     >      [root@localhost bin]# httpd
     >      AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using localhost.localdomain. Set the 'ServerName' directive globally to suppress this message
     >      [root@localhost bin]# ifconfig
     >      lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
     >              inet 127.0.0.1  netmask 255.0.0.0
     >              inet6 ::1  prefixlen 128  scopeid 0x10<host>
     >              loop  txqueuelen 1  (Local Loopback)
     >              RX packets 0  bytes 0 (0.0 B)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 0  bytes 0 (0.0 B)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      veth11: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
     >              inet 192.168.122.169  netmask 255.255.255.0  broadcast 192.168.122.255
     >              inet6 fe80::1c77:33ff:fe33:96bd  prefixlen 64  scopeid 0x20<link>
     >              ether 1e:77:33:33:96:bd  txqueuelen 1000  (Ethernet)
     >              RX packets 19  bytes 2804 (2.7 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 17  bytes 2826 (2.7 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      [root@localhost bin]# 

11. Enable network for 2nd namespaces and config HTTPD

     >      [root@localhost bin]# #sub-ns2
     >      [root@localhost bin]# ip link set veth21 up
     >      [root@localhost bin]# dhclient veth21
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns2/logs /etc/httpd/logs
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns2/run /etc/httpd/run
     >      [root@localhost bin]# mount --bind /tmp/www/new-ns2/www /var/www
     >      [root@localhost bin]# httpd
     >      AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using localhost.localdomain. Set the 'ServerName' directive globally to suppress this message
     >      [root@localhost bin]# ifconfig
     >      lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
     >              inet 127.0.0.1  netmask 255.0.0.0
     >              inet6 ::1  prefixlen 128  scopeid 0x10<host>
     >              loop  txqueuelen 1  (Local Loopback)
     >              RX packets 0  bytes 0 (0.0 B)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 0  bytes 0 (0.0 B)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      veth21: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
     >              inet 192.168.122.108  netmask 255.255.255.0  broadcast 192.168.122.255
     >              inet6 fe80::54aa:13ff:fef0:50f  prefixlen 64  scopeid 0x20<link>
     >              ether 56:aa:13:f0:05:0f  txqueuelen 1000  (Ethernet)
     >              RX packets 19  bytes 2804 (2.7 KiB)
     >              RX errors 0  dropped 0  overruns 0  frame 0
     >              TX packets 17  bytes 2826 (2.7 KiB)
     >              TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
     >      
     >      [root@localhost bin]#


12. Let's try the 3 HTTPD by curl

     >      [nerd@localhost ~]$ for ip in 192.168.122.107 192.168.122.169 192.168.122.108;do
     >      >     echo -n ${ip}:
     >      >     curl http://${ip}
     >      > done
     >      192.168.122.107:root-ns
     >      192.168.122.169:new-ns1
     >      192.168.122.108:new-ns2
     >      [nerd@localhost ~]$
