The following is the definition of the REST sitemap configuration interface (currently!) used in HABmin, and implemented in my modified openHAB REST bundle.

* GET to _/rest/config/sitemap_ will get the list of sitemaps
* GET to _/rest/config/sitemap/name_ will get the detail of the sitemap _name_
* POST to _/rest/config/sitemap/name_ will create a new sitemap _name_. If _name_ already exists an error will be returned.
* POST to _rest/config/sitemap/name?copy=sitemap_ will create a new sitemap _name_ with the same content as existing sitemap _sitemap_. If _name_ already exists an error will be returned. If _sitemap_ does not exist an error will be returned.
* PUT to _/rest/config/sitemap/name_ will save the sitemap configuration
* DELETE to _/rest/config/sitemap/name_ will delete the sitemap _name_

For the GET and PUT of the actual sitemaps, the format is shown below. It's similar (but not the same) as the sitemaps interface used for GUIs. It's cut down - it has no links, widget ids etc - the intention is that the complete sitemap is read and saved at once - not on a per page basis.

Item labels, icons etc are only provided when they are overridden from the defaults - this is consistent with the way the .sitemap files are defined.


```
{
    "label": "Main Menu",
    "widget": [
        {
            "type": "Group",
            "label": "Heating",
            "icon": "heating",
            "widget": [
                {
                    "type": "Frame",
                    "label": "Lounge Thermostat",
                    "widget": [
                        {
                            "type": "Switch",
                            "label": "Lounge Thermostat Enable",
                            "item": "LoungeThermostat_Enable"
                        },
                        {
                            "type": "Setpoint",
                            "label": "Lounge Setpoint [%.0f Â°C]",
                            "minValue": "14",
                            "maxValue": "25",
                            "step": "1",
                            "item": "LoungeThermostat_SetTemp"
                        },
                        {
                            "type": "Text",
                            "item": "LoungeThermostat_RoomTemp"
                        },
                        {
                            "type": "Text",
                            "item": "LoungeThermostat_HeatState"
                        },
                        {
                            "type": "Text",
                            "item": "LoungeThermostat_FloorTemp"
                        }
                    ]
                },
                {
                    "type": "Frame",
                    "label": "Hall Thermostat",
                    "widget": [
                        {
                            "type": "Switch",
                            "label": "Hall Thermostat Enable",
                            "item": "HallThermostat_Enable"
                        },
                        {
                            "type": "Setpoint",
                            "label": "Hall Setpoint [MAP(xxx.yyy):%.0f Â°C]",
                            "minValue": "14",
                            "maxValue": "25",
                            "step": "1",
                            "item": "HallThermostat_SetTemp"
                        },
                        {
                            "type": "Text",
                            "item": "HallThermostat_RoomTemp"
                        },
                        {
                            "type": "Text",
                            "item": "HallThermostat_HeatState"
                        }
                    ]
                },
                {
                    "type": "Frame",
                    "label": "Water Heating",
                    "widget": [
                        {
                            "type": "Switch",
                            "label": "Hot Water Enable",
                            "item": "HallThermostat_HWEnable"
                        },
                        {
                            "type": "Text",
                            "item": "Temperature_Boiler"
                        }
                    ]
                }
            ]
        },
        {
            "type": "Group",
            "label": "Network",
            "icon": "network",
            "widget": [
                {
                    "type": "Frame",
                    "label": "Internet Connection",
                    "widget": [
                        {
                            "type": "Text",
                            "item": "ADSL_BytesReceived"
                        },
                        {
                            "type": "Text",
                            "item": "ADSL_BytesSent"
                        },
                        {
                            "type": "Text",
                            "item": "ADSL_DownlinkSpeed"
                        },
                        {
                            "type": "Text",
                            "item": "ADSL_LinkState"
                        }
                    ]
                },
                {
                    "type": "Frame",
                    "label": "POE Status",
                    "widget": [
                        {
                            "type": "Text",
                            "item": "Switch_POEConsumption"
                        },
                        {
                            "type": "Text",
                            "item": "Switch_POEState2"
                        },
                        {
                            "type": "Text",
                            "item": "Switch_POEState3"
                        },
                        {
                            "type": "Text",
                            "item": "Switch_POEState4"
                        },
                        {
                            "type": "Switch",
                            "item": "Switch_POEEnable2"
                        }
                    ]
                }
            ]
        }
    ]
}
```