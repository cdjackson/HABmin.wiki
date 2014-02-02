_HABmin_ provides the ability to query a persistence store and graph the data.

Note that if there are more than 1000 data points to plot, _HABmin_ will subsample the data to speed up the plotting.

![Chart Window Recall](https://raw.github.com/wiki/cdjackson/HABmin/habmin_graph_recall.png)

## Saving charts
HABmin allows you to save a chart and restore it with a single click. The save window allows considerable customisation of the graphing, from the line style, colour and width, to axis customisation.  Once the chart is saved, it can be loaded again in the _Graph List_ window from where it is also possible to edit the chart definition.

![Chart Save Window](https://raw.github.com/wiki/cdjackson/HABmin/habmin_graph_save.png)

Up to 8 channels can be specified in a graph, and 4 axis can be defined.

The following parameters can be configured for each item
* The label text printed in the legend
* The axis on which the item will be positioned
* The type of graph to print (eg. line, spline, area, bar)
* The ability to remove the legend all together for an item
* Line colour, width and style.
* Marker colour and symbol

The following parameters can be configured for each axis
* Title text
* Data format
* Maximum and minimum values (note that this doesn't necessarily set the actual values if there are multiple axis since it will align the axis).
* Positioning of the axis (left or right of the chart)