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