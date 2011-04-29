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

Optional Dependencies:

* gcc - dynamic cython module compiling

### Installing From Arch Linux Packages
The Arch Linux Salt package is available in the Arch Linux AUR (if you like Salt vote for it on the Arch Linux AUR) [[https://aur.archlinux.org/packages.php?ID=47512]].

For help using packages in the Arch Linux AUR:

[[https://wiki.archlinux.org/index.php/AUR]]

## Simple Configuration
The Salt configuration is very simple, the only requirement for setting up a salt master and minion is to set the location of the master in the minion configuration file. The configuration files will be installed to /etc/salt and are named after the respective components:

* /etc/salt/master - The salt-master configuration
* /etc/salt/minion - The salt minion configuration

To make a minion check into the correct master simply edit the master variable in the minion configuration file to reference the master dns name or ipv4 address.

For further configuration information consult the configuration guide.

## Running Salt
To run Salt you need to ensure that a master and a minion are running and referencing each other. Starting the master and minion daemons is done with the respective commands:

To run the master as a daemon:
```bash
salt-master -d
```
To run the master in the foreground:
```bash
salt-master
```
To run the minion as a daemon:
```bash
salt-minion -d
```
To run the minion in the foreground:
```bash
salt-minion
```

Init scripts are available for Arch Linux:
```bash
/etc/rc.d/salt-master start
/etc/rc.d/salt-minion start
```

## Manage Salt Public Keys
Salt manages authentication with RSA public keys. the keys are managed on the salt master via the saltkey command. Once a salt minion checks into the salt master the salt master will save a copy of the minion key. Before the master can send commands to the minion the key needs to be "accepted". This is done with the saltkey command. Saltkey can also be used to list all of the minions that have checked into the master.

List the Accepted and Unaccepted salt keys:
```bash
saltkey -L
```

Accept a minion key:
```bash
saltkey -a <minion id>
```

Accept all Unaccepted minion keys:
```bash
saltkey -A
```

Saltkey can also print out the contents of the minion keys so that they can be verified:
```bash
saltkey -p <minion id>
```

Once some of the minions are communicating with the master you can move on to using the salt command to execute commands on the minions - [[Using-the-Salt-Client-API]]