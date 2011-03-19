# Salt Configuration Guide
The Salt system is amazingly simple and easy to configure, the two components of the salt system each have a respective configuration file. The salt-master is configured via the master configuration file, and the salt-minion is configured via the minion configuration file.

## Configuring the Salt Master
The configuration file for the salt-master is located at /etc/salt/master. The available options are as follows:

### interface 
The local interface to bind to, the default is all interfaces, or 0.0.0.0. 

The syntax is:
```yaml
interface: 192.168.0.1
```

### publish_port
The network port to set up the publication interface, the default publish_port is 4505.

The syntax is:
```yaml
publish_port: 4505
```

### worker_threads
The number of threads to start for receiving commands and replies from minions. If minions are stalling on replies because you have many minions, raise the worker_threads value. The default is 5.

The syntax is:
```yaml
worker_threads: 5
```

### ret_port
The port used by the return server, this is the server used by Salt to receive execution returns and command executions. The default is 4506.

The syntax is:
```yaml
ret_port: 4506
```

### pki_dir
The directory to store the pki authentication keys. Default is /etc/salt/pki

The syntax is:
```yaml
pki_dir: /etc/salt/pki
```

### cachedir
The location used to store cache information, particularly the job information for executed salt commands. Default is /var/cache/salt

The syntax is:
```yaml
cachedir: /var/cache/salt
```

### open_mode
Open mode is a dangerous security feature. One problem encountered with pki authentication systems is that keys can become "mixed up" and authentication begins to fail. Open mode turns off authentication and tells the master to accept all authentication. This will clean up the pki keys recieved from the minions. Open mode should not be turned on for general use, open mode should only be used for a short period of time to clean up pki keys. To turn on open mode the value passed must be "True". Default is False

The syntax is:
```yaml
open_mode: True
```

## Configuring the Salt Minion
The Salt Minion configuration is very simple, typically the only value that needs to be set is the master value so the minion can find its master.

### master
The hostname or ipv4 of the master. Default is mcp

The syntax is:
```yaml
master: mcp
```

### master_port
The port of the master ret server, this needs to coincide with the ret_port option on the salt master. Default is 4506

The syntax is:
```yaml
master_port: 4506
```

### pki_dir
The directory used to store the minion's public and private keys. Default is /etc/salt/pki

The syntax is:
```yaml
pki_dir: /etc/salt/pki
```

### hostname
This value is used to statically set the default indentification name for the minion, while this value is called hostname, salt has no hard requirement on DNS resolution and this value does not need to be the hostname. Default is the hostname as it is returned by the python call: socket.getfqdn()

The syntax is:
```yaml
hostname: foo.bar.com
```

### cachedir
The location for minion cache data. Default is /var/cache/salt

The syntax is:
```yaml
cachedir: /var/cache/salt
```

### disable_modules
The event may occur in which the administrator desires that a minion should not be able to execute a certain module. The sys module is built into the minion and cannot be disabled. By default all modules are enabled.

The syntax is:
```yaml
disable_modules: [cmd,virt,test]
```

### open_mode
Open mode can be used to clean out the pki key recieved from the salt master, turn on open mode, restart the minion, then turn off open mode and restart the minion to clean the keys. Default is False

The syntax is:
```yaml
open_mode: True
```