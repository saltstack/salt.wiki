![SaltStack Logo](http://static.squarespace.com/static/524cf70fe4b05018590c3fb3/t/52718a36e4b079ec23e2c895/1383172756774/SaltStack%20logo%20-%20black%20on%20white.png?format=300w)

Salt is a powerful remote execution manager that can be used to administer servers in a fast and efficient way.

Salt allows you to execute commands simultaneously on all of, or a select number of, machines at once. Salt also allows you to remotely configure these machines using simple to read and write yaml syntax.

For example, you can check the status of all of your servers with a command like this:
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

Save the above file as apache.sls then apply it to your hosts.

```
salt '*' state.sls apache
```

Then salt will install apache and ensures the service is running.

It really is that simple!

Salt documentation has moved to:
[http://docs.saltstack.com](http://docs.saltstack.com/)

If you wish to contribute to the salt documentation we are excited to work with you! The documentation is in the salt git repository under the doc directory and is managed by sphinx:
[Docs Directory](https://github.com/saltstack/salt/tree/develop/doc)

There also is a [cheat-sheet](https://github.com/saltstack/salt/wiki/Cheat-Sheet) available for quick reference.