The binding configuration window allows the configuration of generic binding configuration parameters. These are parameters that are not specific to an item, and might include parameters on the operation of the binding, or definition of interfaces.

![Binding Config Screen](https://raw.github.com/wiki/cdjackson/HABmin/habmin_bindingconfig.png)
 
Clicking on a binding name will present the binding properties on the right of the window. All configurable properties for the selected binding will be listed, and you can freely edit them.
Clicking on the "Add Interface" button will produce a prompt for an interface name. Interfaces are often defined in the binding configuration, and their properties (eg, address, port etc) set there, and then only the interface name used in the item bindings. This improves readability of the item configuration and makes it easier to change the interface as an address or configuration item only needs to change once, and not for every item.
Once you have created a new interface, the properties for the interface will be presented in the properties list.
 
Once all the configuration is finished, click the Save button. This will write the properties back to openHAB. A box will appear to confirm that the save was successful or if there was an error.