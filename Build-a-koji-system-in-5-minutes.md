## Goals
We will show how to setup a koji system on [CentOS 6]() in 5 minutes.
## Requirements
Please reference following links to install [procszoo](https://github.com/xning/procszoo)
1. [Install procszoo requirements](https://github.com/xning/procszoo#requirements).
2. [Install procszoo](https://github.com/xning/procszoo#install)
3. [Install EPEL](https://fedoraproject.org/wiki/EPEL/FAQ#How_can_I_install_the_packages_from_the_EPEL_software_repository.3F)
4. [Install koji components](https://docs.pagure.org/koji/server_howto/)

## Issues
1. The *setarch* is not a package, it's a command line from the package [util-linux-ng](https://github.com/karelzak/util-linux).
2. The SSL certificate key file path is wrong. The [Server How To](https://docs.pagure.org/koji/server_howto/) says

        SSLCertificateKeyFile /etc/pki/koji/certs/kojihub.key

     The right one should be

        SSLCertificateKeyFile /etc/pki/koji/private/kojihub.key
