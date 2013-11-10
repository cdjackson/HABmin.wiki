The Z-Wave configuration page allows reading and writing of node configuration parameters (and hopefully soon associations).

It (currently) requires the OZW XML configuration files to be in the etc/zwave/config directory.

On startup, the interface will just list the nodes and if the node type is found in the z-wave product database, it will list the manufacturer and product types for all known nodes. Clicking on "Parameters" under a node will allow you to click on a "Refresh" button which will request all the parameters for a node. These will then be listed  (if you don't click on the "Refresh" button, then no values will be listed since actual values aren't known).

If the manufacturer and/or product aren't known, then the interface will list the manufacturer ID, device ID and device type. This will allow these devices to be added to the configuration database.

The image below shows the (current) interface.

![Z-Wave Config Screen](habmin_zwave.png)