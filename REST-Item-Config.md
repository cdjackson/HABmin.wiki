The item config RESTful interface (currently!) used in HABmin is defined below.

* GET to _/rest/config/items_ will list all the items and their configuration
* GET to _/rest/config/items/name_ will list the configuration for item _name_
* PUT to _/rest/config/items/name_ will list the configuration for item _name_ (not implemented yet)
* POST to _/rest/config/items/name_ will create a new item _name_ (not implemented yet)
* DELETE to _/rest/config/items/name_ will delete the item _name_ (not implemented yet)

Below is the format of the data returned for items. This is the raw configuration data from the model - it includes the binding strings, groups, label etc. Note that the label is split into different components (label, format, mapping, unit) so that it can be presented separately in the user interface.


```
{
    "item": [
        {
            "type": "GroupItem",
            "name": "Router",
            "groups": [
                "All",
                "Network"
            ]
        },
        {
            "type": "NumberItem",
            "name": "ADSL_BytesReceived",
            "icon": "network",
            "binding": "snmp",
            "label": "ADSL Bytes Received",
            "units": "",
            "format": "%d",
            "groups": "Router",
            "bindings": "<[192.168.2.253:public:.1.3.6.1.2.1.2.2.1.10.10:10000]"
        },
```