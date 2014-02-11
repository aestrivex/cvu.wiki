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

An ordering file looks something like this
`lh_frontalpole
 lh_parstriangularis
 lh_superiorfrontal
 delete
 lh_anteriorcingulate
 ...`

The `delete` keyword has a special meaning, which we will see later.


To load your data, you'll have to first load the parcellation and then the adjacency matrix.

First, click on "load a parcellation".  You'll see this window:
![](http://techhouse.org/~nietzsche/cvu/cvu_gs_2.png)

For now, leave all of the fields that are filled in as they are. Next to the parcellation field, type "laus125".  For "label display order", click the button and navigate to `/path_to_cvu/orders/laus125_alph.txt`

You should see this:
![](http://techhouse.org/~nietzsche/cvu/cvu_gs_3.png)

What has happened is that we loaded a parcellation called "laus125".  This parcellation is represented by two annotation files in `path_to_cvu/cvu/fsavg5/label` called `lh.laus125.annot` and `rh.laus125.annot`.  These files are in freesurfer annotation format.  If your data does not use one of the Lausanne parcellation schemes (see Cammoun et al. 2012), then you will have to create a file like that.  You can do it using freesurfer's `mris_label2annot` if you have label files for your ROIs.  You should store the annotations in the `label` subject's freesurfer reconstruction, and you'll just need to set the `SUBJECTS_DIR` and `SUBJECT` fields accordingly when you load the parcellation. Specifically, cvu will look for the annotation files in `$SUBJECTS_DIR/$SUBJECT/label`.

The sample visualizations we've seen so far use the _fsaverage5_ average brain. This is ok, even if our subject is not as symmetrical as fsaverage5, because we are looking for the complex properties of networks. However, if you specify your subject in place of 'fsavg5', you can look at your subject's morphology too.


Now, let's load a matrix. You can load the sample matrix provided at `path_to_cvu/cvu/data/sample_laus125.npy`. It should look like this:
![](http://techhouse.org/~nietzsche/cvu/cvu_gs_4.png)