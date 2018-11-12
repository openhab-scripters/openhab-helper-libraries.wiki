## [Jython Modules](/automation/lib/python/openhab/README.md)
<ul>

One of the benefits of Jython over the openHAB Xtext scripts is that you can use the full power of Python packages 
and modules to structure your code into reusable components. 
The following are some initial experiments in that direction.
In order to use them, these modules will need to be copied to a subdirectory of `/automation/lib/python/`.

#### Modifying Modules
<ul>

Changes to a module will not take effect until all other modules and scripts that have imported it have been reloaded. 
Restarting OH will remedy this, but another option is to use the reload() function:

```
import myModule
reload(myModule)
import myModule
```
If using imports like `from openhab.triggers import when`, or if the module is in a package, you will need to use:
```
import sys
from openhab.triggers import when
reload(sys.modules['openhab.triggers'])
from openhab.triggers import when
```
... or import the whole module to reload it...
```
from openhab.triggers import when
import openhab.triggers
reload(openhab.triggers)
from openhab.triggers import when
```
</ul>