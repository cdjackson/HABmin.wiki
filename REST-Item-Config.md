The item config RESTful interface (currently!) used in HABmin is defined below.

* GET to _/rest/config/items_ will list all the items and their configuration
* GET to _/rest/config/items/name_ will list the configuration for item _name_
* PUT to _/rest/config/items/name_ will list the configuration for item _name_ (not implemented yet)
* POST to _/rest/config/items/name_ will create a new item _name_ (not implemented yet)
* DELETE to _/rest/config/items/name_ will delete the item _name_ (not implemented yet)

Below is the format of the data returned for items. This is the raw configuration data from the model - it includes the model, binding strings, groups, label, persistence etc. Note that the label is split into different components (label, format, mapping, unit) so that it can be presented separately in the user interface.


```
{
    "item": [
        {
            "model": "heatmiser",
            "type": "GroupItem",
            "name": "Heating",
            "groups": "All"
        },
        {
            "model": "heatmiser",
            "type": "SwitchItem",
            "name": "LoungeThermostat_Enable",
            "icon": "heating",
            "binding": "heatmiser",
            "label": "Lounge Heating Enable",
            "units": "",
            "format": "%s",
            "groups": "Heating",
            "bindings": "2:ONOFF",
            "persistence": {
                "service": "rrd4j",
                "group": "Heating",
                "strategies": [
                    "everyChange",
                    "everyMinute",
                    "restoreOnStartup"
                ]
            }
        },
        {
            "model": "owserver",
            "type": "NumberItem",
            "name": "Temperature_Boiler",
            "icon": "temperature",
            "binding": "owserver",
            "label": "Boiler Temperature",
            "units": "Â°C",
            "format": "%.1f",
            "groups": [
                "Temperature",
                "OneWire"
            ],
            "bindings": "<ow1:F90000012A608428:Temperature:10000",
            "persistence": [
                {
                    "service": "db4o",
                    "group": "Temperature",
                    "strategies": [
                        "everyChange",
                        "everyHour"
                    ]
                },
                {
                    "service": "logging",
                    "group": "Temperature"
                },
                {
                    "service": "rrd4j",
                    "group": "Temperature",
                    "strategies": [
                        "everyMinute",
                        "restoreOnStartup"
                    ]
                },
                {
                    "service": "sql",
                    "group": "Temperature",
                    "strategies": [
                        "everyChange",
                        "everyHour"
                    ]
                }
            ]
        },
```