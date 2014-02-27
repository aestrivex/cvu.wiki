Each brain network in cvu has three views, the 3D brain, matrix, and circle views. This page describes the buttons used to interact with these views.

## 3D Brain
####Connections

Left clicking on nodes in the 3D brain view causes all connections not local to that node to be temporarily hidden. This also causes these only these nodes to be shown in the circle view. The same effect can be achieved for a specifically named node by clicking on the `Choose node` button and scrolling to that node. However, all connections shown are subject to the thresholding, hemispheric, and module display constraints in the connection settings tab of the options menu.

Right clicking undoes this, and shows all connections, subject to the contraints provided in the options of the connections menu.

####Panning, Zooming, Rotating

####Keypresses

####Toolbar

## Matrix

The matrix has very little interactivity, however it can be panned and zoomed.

To pan, left click and drag the matrix in the desired direction. To zoom out, hover over the matrix and move the mouse wheel down; to zoom in, move the mouse wheel up.

In previous versions of cvu, clicking on parts of the matrix would cause only connections from that row to be shown -- connections were updated on the 3D brain and circle views corresponding to the node at that row were also shown. Additionally, other rows on the matrix were colored in gray while only the corresponding row was shown. This visualization did not make any sense nor provide anything useful, and often caused annoyance by accidentally clicking on the matrix when the user intended to click on one of the buttons to the right of the matrix.

## Circle

#### Connections

To isolate connections emanating from a single node, left click on any of the colored nodes on the circumference of the circle. The connections from that node will show, as below:

![](http://techhouse.org/~nietzsche/cvu/cvu_if_1.png)

These connections are shared with the 3D brain view (updating one view will also update the other, unless circle rendering is turned off in the options menu) and obeys all of the settings in the connections tab in the options panel.

Right clicking anywhere in the figure will cause all connections to be displayed (again, respecting the threshold and other connection settings).

![](http://techhouse.org/~nietzsche/cvu/cvu_if_2.png)

#### Tooltip

Hovering over a node will cause a tooltip to display with the name of that node. This is meant to ensure that the user can identify the node names, even when the names are not displayed on the figure due to space constraints (see [[circle plot labels|Usage details (advanced)#Circle plot labels]].

![](http://techhouse.org/~nietzsche/cvu/cvu_if_3.png)

The node names can also be determined by cross-referencing the colors on the circumference with those displayed in the color legend, by clicking on the `Color legend` button (as long as those colors are not currently reflecting module identity or scalar values instead).