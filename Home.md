![SaltStack Logo](http://saltstack.org/static/img/salt-logo-40.png)

Salt is a powerful remote execution manager that can be used to administer servers in a fast and efficient way.

Salt allows you to execute commands simultaneously on all of, or a select number of, machines at once. Salt also allows you to remotely configure these machines using simple to read and write yaml syntax.

For example, you can check the uptime of all of your servers with a command like this:
```
salt '*' test.ping
```

You can install packages, create users, check out git repositories, and a whole lot more with SALT too:
```
apache:
   pkg:
     - installed
   service:
     - running
     - require:
       - pkg: apache
```

The above file installs apache and ensures the service is running.

It really is that simple!

Salt documentation has moved to the salt homepage:
[Saltstack.org](http://saltstack.org)

If you wish to contribute to the salt documentation we are excited to work with you! The documentation is in the salt git tree under the doc directory and is managed by sphinx:
[Docs Directory](https://github.com/saltstack/salt/tree/master/doc)

There also is a [cheat-sheet](https://github.com/saltstack/salt/wiki/Cheat-Sheet) available for quick reference.