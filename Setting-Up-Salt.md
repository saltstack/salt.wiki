# Setting Up Salt
The Salt system setup is amazingly simple, as this is one of the central design goals of Salt. Setting up Salt only requires that the salt master be running and the salt minions point to the salt master.
## Installing Salt
As of this writing packages for salt only exist for Arch Linux, but rpms and debs will be available in the future (contributions welcome).
### Installing From the Source Tarball
Download the latest source tarball from the github downloads directory for the salt project:

https://github.com/thatch45/salt/downloads

Next, untar the tarball and run the setup.py as root:
```bash
tar xvf salt-<version>.tar.gz
cd salt-<version>
python2 setup.py install
```
#### Salt Dependencies
This is a basic python setup, nothing fancy. Salt does require a number of dependencies though, all of which should be available in your distribution's packages.

* python2.7 - python2.6 should work, but it is untested
* pyzmq - zeromq python bindings
* python-m2crypto Crypto backend
* python-yaml - Reading configuration files
* pycrypto - Another crypto backend
* facter - Gathers information about minions

### Installing From Arch Linux Packages
The Arch Linux Salt package is available in the Arch Linux AUR (if you like Salt vote for it on the Arch Linux AUR) [[https://aur.archlinux.org/packages.php?ID=47512]].

For help using packages in the Arch Linux AUR:

[[https://wiki.archlinux.org/index.php/AUR]]
