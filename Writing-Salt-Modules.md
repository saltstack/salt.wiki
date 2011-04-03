# Easy Modules to write
Salt modules are amazingly simple to write, just write a regular python module or a regular cython module and place it in the salt/modules directory.

Since Salt modules are just python/cython modules there are no restraints as to what you can put inside of a salt module, and if a salt module has errors and cannot import the salt minion will continue to load without issue, the module with errors will simply be omitted.

If adding a cython module the file must be named <modulename>.pyx so that the loader knows that the module needs to be imported as a cython module. The compilation of the cython module is automatic and happens when the minion starts, so only the *.pyx file is required.

# Magic tools
Salt interacts with the exceptional tool from Puppet Labs, Facter to provide modules information about the underlying system. This allows for modules to be written dynamically. It is also the intent of the Salt development team to include more "Magic tools" as time goes on.

The values returned by running facter on the minion are available in a dict by the name of __facter__ and can be accessed from within callable objects in the python module.

To see the contents of the facter dict for a given system in your deployment run the test function:

```bash
salt 'hostname' test.facter
```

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