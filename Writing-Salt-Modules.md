# Easy Modules to write
Salt modules are amazingly simple to write, just write a regular python module or a regular cython module and place it in the salt/modules directory.

Since Salt modules are just python/cython modules there are no restraints as to what you can put inside of a salt module, and if a salt module has errors and cannot import the salt minion will continue to load without issue, the module with errors will simply be omitted.

If adding a cython module the file must be named <modulename>.pyx so that the loader knows that the module needs to be imported as a cython module. The compilation of the cython module is automatic and happens when the minion starts, so only the *.pyx file is required.

# Preloaded Modules Data
When interacting with modules often it is nice to be able to read information dynamically about the minion, or load in configuration parameters for a module. Salt allows for different types of data to be loaded into the modules by the minion, as of this writing salt loads information gathered from the salt grains system and from the minion configuration file.

## Grains Data
The salt minion detects information about the system when started. This allows for modules to be written dynamically with respect to the underlying hardware and OS. This information is referred to as salt grains, or "grains of salt". The grains system was introduced to replace facter, since relying on a ruby application from a python application was both slow and inefficient. Grains support replaces facter in all releases after 0.8

The values detected by the salt grains on the minion are available in a dict by the name of __grains__ and can be accessed from within callable objects in the python modules.

To see the contents of the grains dict for a given system in your deployment run the grains.items function:

```bash
salt 'hostname' grains.items
```

To use the __grains__ dict simply call it as a python dict from within your code, an excellent example is available in the grains module: [[https://github.com/thatch45/salt/blob/master/salt/modules/grains.py]]

## Module Configuration
Since parameters for configuring a module may be desired, salt allows for configuration information stored in the main minion config file to be passed to the modules.

Since the minion configuration file is a yaml document, arbitrary configuration data can be passed in the minion config that is read by the modules. It is STRONGLY recommended that the values passed in the configuration file match the module. This means that a value intended for the test module should be named test.<value>.

Configuration also requires that default configuration parameters need to be loaded as well. This can be done simply by adding the __opts__ dict to the top level of the module.

The test module contains usage of the module configuration, and the default configuration file for the minion contains the information and format used to pass data to the modules.
[[https://github.com/thatch45/salt/blob/master/salt/modules/test.py]]
[[https://github.com/thatch45/salt/blob/master/conf/minion]]

# Documentation
Salt modules are self documenting, the sys.doc function will return the documentation for all available facter modules:

```bash
salt '*' sys.doc
```
This function simple prints out the docstrings found in the modules, when writing salt modules, please follow the formating conventions for docstrings as they appear in the other modules.

# How Functions are Read
In Salt python callable objects contained within a module are made available to the salt minion for use. The only exception to this rule is a callable object with a name starting with an "_".

## Objects Loaded Into the Salt Minion:
```python
def foo(bar):
    return bar

class baz:
    def __init__(self, quo):
        return quo
```
## Objects NOT Loaded into the Salt Minion

```python
def _foobar(baz): # Preceded with an _
    return baz

cheese = {} # Not a callable python object
```