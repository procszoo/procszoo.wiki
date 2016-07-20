While RHEL6 and CentOS 6 kernel support net namespace, but the iproute and python-pyroute2 package in their official repos don't support *net* namespace. Hence we need to build the two packages ourself.

For iproute package, a good news is that [fedora openstack-EPEL-6](https://repos.fedorapeople.org/repos/openstack/EOL/openstack-icehouse/epel-6/) repo has a available version, but the bad news is that they only build the package for the x86_64 arch. Hence if you has an x32 workstation, you need download the [src package](https://repos.fedorapeople.org/repos/openstack/EOL/openstack-icehouse/epel-6/iproute-2.6.32-130.el6ost.netns.2.src.rpm) and build it yourself.

While you can build the iproute package by *rpmbuild* command directly, the smart way I think is to build it by [mock](https://fedoraproject.org/wiki/Mock?rd=Subprojects/Mock) like this

    # suppose you have installed and setup mock
    wget -c https://repos.fedorapeople.org/repos/openstack/EOL/openstack-icehouse/epel-6/iproute-2.6.32-130.el6ost.netns.2.src.rpm
    mock --rebuild iproute-2.6.32-130.el6ost.netns.2.src.rpm
    # mock will report where the building packages are
    cd path_to_result
    sudo yum -y install $(ls iproute-*.rpm | grep -v src | grep -v debuginfo)

For package python-pyroute2, we need it support net namespace, hence we build a more latest version. Download [python-pyroute2.f24](http://download.fedoraproject.org/pub/fedora/linux/releases/24/Everything/source/tree/Packages/p/python-pyroute2-0.3.15-2.fc24.src.rpm) and build it like this

    wget -c http://download.fedoraproject.org/pub/fedora/linux/releases/24/Everything/source/tree/Packages/p/python-pyroute2-0.3.15-2.fc24.src.rpm
    mock --rebuild python-pyroute2-0.3.15-2.fc24.src.rpm
    cd path_to_result
    sudo yum -y install $(ls python-pyroute2* | grep -v src | grep -v debuginfo)

Then, you need try *ip* command again, like this

    ip nets

The *ip* command shouldn't complain 'Object "nets" is unknown' again.

For python-pyrotue2 package, you can try following test codes, I copy them from [pyroute2 doc](https://pypi.python.org/pypi/pyroute2)

    from pyroute2 import netns
    # create netns
    netns.create('test')
    # list
    print(netns.listnetns())
    # remove netns
    netns.remove('test')

And please make sure that you try the above test codes as a *super user*, or you cannot create a *net* namespace.