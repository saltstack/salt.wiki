# The Salt Command Line Client
Salt can be controlled by a command line client as root on the salt master. The salt command line client uses the salt client api to communicate with the salt master server. The salt client is straightforward and simple to use.

Using the salt client commands can be easily sent to the minions.

## Using the Salt Command
The salt command needs a few components to send information to the salt minions. The target minions need to be defined, the function to call and any arguments the function requires.

### Defining the Target Minions
The first argument passed to salt, defines the target minions, the target minions are accessed via their hostname. The default target type is a bash glob:
```bash
salt '*foo.com' sys.doc
```

Salt can also define the target minions with regular expressions:
```bash
salt -E '.*' cmd.run 'ls -l | grep foo'
```

Or to explicitly list hosts, salt can take a list:
```bash
salt -L foo.bar.baz,quo.qux cmd.run 'ps aux | grep foo'
```

### Calling the function
The function to call on the specified target is placed after the target specification.

#### Finding Available Minion Functions
The salt functions are self documenting, all of the function documentation can be retried from the minions via the sys.doc function:

```bash
salt '*' sys.doc
```