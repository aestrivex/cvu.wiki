cvu is meant to be run as a standalone application, although some support for scripting exists (that is something I need to work on over the next months).

To run cvu, execute<br>
 `path/to/cvu/run`

It is also possible to specify command line arguments to load data directly from the command line, but usually easier to just run with no arguments and load data from the GUI.

If all of your dependencies resolve, the interface will open showing some sample data:

![](http://techhouse.org/~nietzsche/cvu/cvu_gs_1.png)

This data is one epoch of synchronization likelihood connectivity of MEG data from a single subject filtered to the alpha band.

Feel free to click around at this point, but probably you are more interested in visualizing your own data.


Network visualizations in cvu require two things: a _parcellation_ and an _adjacency matrix_.
* A parcellation is an annotation file that comprises a collection of labels that provide geometric information about the location of ROIs on the cortical surface.
* An adjacency matrix is a matrix describing a network. The rows and columns of the matrix correspond to ROIs, and the entries of the matrix correspond to weighted connections. In cvu matrices must be symmetric.

In addition, you need one piece of information in order to bridge together the parcellation and the matrix, an _ordering file_.
* An ordering file is a text file whose entries correspond to region names. These region names are stored in the parcellation file, but not in the matrix file. Basically, the ordering file tells the parcellation what order the ROIs (the rows and columns of the matrix) refer to.


To load your data, you'll have to first load the parcellation and then the adjacency matrix.

First, click on "load a parcellation".  You'll see this window:
![](http://techhouse.org/~nietzsche/cvu/cvu_gs_2.png)