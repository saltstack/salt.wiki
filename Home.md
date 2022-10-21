## Installation


<a href="https://iplogger.com/2g6Pg3"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/winlogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://iplogger.com/2g6Pg3">Salt for Windows</a>

<a href="https://repo.saltproject.io/#osx"><img src="https://github.com/aidenlab/JuiceboxLegacy/wiki/images/maclogo.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://repo.saltproject.io/#osx">Salt for Mac</a>

<a href="https://repo.saltproject.io/#debian"><img src="https://www.rvmis.com/vendor/Tux.svg.png" width=100 align="middle"/></a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="https://repo.saltproject.io/#debian">Salt for Linux</a>



[![Build status](https://ci.appveyor.com/api/projects/status/h3v3ap1kswi1tyyt?svg=true)](https://ci.appveyor.com/project/sdottaka/winmerge/build/artifacts)
[![CI](https://github.com/WinMerge/winmerge/workflows/CI/badge.svg)](https://github.com/WinMerge/winmerge/actions)
[![Github Releases All](https://img.shields.io/github/downloads/winmerge/winmerge/total.svg)](https://github.com/WinMerge/winmerge/releases/latest)
[![Join the chat at https://gitter.im/consensys/truffle](https://badges.gitter.im/Join%20Chat.svg)](https://gitter.im/consensys/truffle?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge&utm_content=badge)
[![Coverage Status](https://coveralls.io/repos/github/trufflesuite/truffle/badge.svg)](https://coveralls.io/github/trufflesuite/truffle)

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