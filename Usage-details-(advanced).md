This page is a smattering of details about how the program runs. This information reflects design choices about the program that were made in order to maximize its flexibility while still offering reasonable automatic performance.

This section documents the design logic of how cvu chooses to represent
much of its data.  Selecting an appropriate visualization of any type of data
is, in principle, a hard problem to solve.  Therefore, some of the choices
for design and data representation for brain network data are logical and might
constitute the simplest possible representations of that data, but may still 
not necessarily be intuitive to use or understand.

As such, this section is devoted to explaining topics that are not immediately
obvious from using the program.  Some of which are critical for using
cvu correctly and understanding what it is doing!

## Command line arguments

In order to display connectivity, from your data cvu requires three things:

*A Freesurfer parcellation (freesurfer .annot files, GIFTI support coming soon)
*An ordering file (a text file with ROI names)
*A matrix (common matrix formats such as .npy, .mat, or .txt)

The recommended program operation is to run the program with no arguments. That way, the program will automatically display some sample data and you will be able to specify all of these items via the GUI (see [[Getting Started]]).

However, it is also possible to load these arguments, and more, using the command line.


*`-d greg, --subjects-dir=greg` The location of SUBJECTS_DIR, which is used to determine the location of the annotation, surface, and segmentation files, as well as any files used to register the diffusion to anatomical space with tractography. The default value of this argument is `path_to_cvu/cvu`, which is meant to be used with fsaverage5. If you specify this argument, you will also have to provide a parcellation, surface, and subject name, along with an appropriate ordering file (specifying visualization order, but you can also optionally specify adjmat order: see [[Getting Started]]), along with an appropriate adjacency matrix.
*`-p greg, --parc=greg` The parcellation stem. The parcellations will be located at `${SUBJECTS_DIR}/label/lh.greg.annot` and `${SUBJECTS_DIR}/label/rh.greg.annot` (freesurfer format). If these files do not exist, `${SUBJECTS_DIR}/label/*h.greg.gii` (GIFTI format) will be checked.  The default value of this argument is `sparc`, a custom parcellation for the sample data. If this argument is provided to the command line, you will have to provide at least an ordering file and an appropriate adjacency matrix.
*`-s greg --surf=greg` The surface type to be used. The surfaces will be located at `${SUBJECTS_DIR}/surf/lh.greg` and `${SUBJECTS_DIR}/surf/rh.greg` (freesurfer format). If these files do not exist, `${SUBJECTS_DIR}/surf/lh.greg.gii` and `${SUBJECTS_DIR}/surf/rh.greg.gii` (GIFTI format) will be checked. The default value of this argument is `pial`. You could safely change this to an appropriate surface, such as `white`, without specifying additional arguments. Using the `inflated` surface is not recommended, but is okay for visualizing just a single hemisphere.
*`-o greg.txt, --order=greg.txt` Location of the ordering file. This ordering file specifies visualization (or parcellation) order, not matrix order (see [[Getting Started]]).  You should make sure this ordering file corresponds to your choice of parcellation and matrix.  The default value is an ordering
file consisting of the entries of the `sparc` parcellation in alphabetical order.
*`-a greg.mat, --adjmat=greg.mat` Location of the adjacency matrix. The default value is the sample data, a 138x138 matrix registered to the `sparc` parcellation.
*`--adj-order greg.txt` Location of a second ordering file used to specify the matrix order of the provided matrix. The default value is None.
*`-q` Quiet, turns off some of the messages that are printed to the console during program operation. Does
not affect the errors shown in the GUI.
*`-v` Verbose (currently does nothing)
*`--max-edges 46000` Discards all but the strongest ~46000 connections.  See the section on max edges below
*`-h --help` Display a description of the allowed arguments.
*`--script` Runs a script.  See [[Scripting]]

*It is important to note that, everything you can do using the command line, you can also do from within
the GUI.* The only exceptions are for a few operations that only have an effect on the console. Running an external script can be done within the program, but also from the command line. Verbosity or quietness level also only affects the console output, and you cannot adjust it from the GUI, but this is mostly useful only for purposes of debugging.


There is only one thing you can do in the command line that cannot also be done
in the GUI: specify the verbosity level.  This does not affect anything except
how much infomation is printed to stdout or stderr.

## max-edges and thresholds

A little bit of explanation is required to understand the purpose of the 
max-edges option.  When the number of connections is too large, several things
happen.  One thing that can happen is that there are too many connections for 
effective visualization; there is too much data to usefully see or make sense of
anything.  This occurs at around roughly 500 connections (play around with the 
threshold slider to examine this effect).  Another thing that can happen is that
cvu has to repeatedly process a very large number of connections, and so becomes
very slow.  This occurs at around roughly 40000 connections.  In order to 
improve performance, by default the program (i.e. when --max-edges is not 
specified or left as 0) will discard all but the first 20000 connections.  This 
is a soft cap that examines the value of the 20000th strongest connection and 
includes all connections with an equal value to it, so in practice
the real max may be slightly higher.  Note that if the soft max considerably 
exceeds the hard max, the excess connections will be discarded -- again, to 
override this behavior, increase max-edges.

Nonetheless, there may be purposes for which users want to work with more 
connections than that.  There are two reasons I can imagine to do that: 
generation of extremely high-resolution images, or calculation of graph 
statistics on high-resolution data.

**IMPORTANT TL;DR** If you do nothing, and ignore max-edges whenever you load 
data, only the 20000 strongest connections will be displayed!

After the roughly 20000 or max-edges connections are removed, there is an 
additional threshold which limits the number of connections to display.  This 
threshold is different from the max-edges cutoff in that the program keeps track
of all of the connections that are not being displayed because they are under 
threshold, but all connections below the max-edges cutoff are discarded entirely
and cannot be recovered without loading the adjacency matrix file again with a 
higher value of max-edges.  As such, any graph statistics that you might 
calculate with the new threshold will take into account all of the invisible 
connections up to the max-edges cutoff (but many of these statistics will 
examine only a proportion of these connections).

The display threshold can be either proportional or absolute.  If it is 
proportional, it will be a number between 0 and 1 -- for instance, if pthresh is
.90, 10% of connections will be displayed and 90% will be thresholded.  If the 
threshold is absolute, any connections with an edge value exceeding the value 
of the threshold will be preserved.  As a rule of thumb, the proprtional 
threshold is more valuable for exploratory analysis, and the absolute threshold
is more valuable for generating figures and visualizing statistics.

### Datasets and View manager

cvu is divided into multiple ''datasets.''  When the program starts, only
one dataset is shown.  It is called "sample data" because it usually represents
the sample dataset except when cvu is started with command line arguments.  Even
if the program is started with command line arguments such that another matrix is
displayed and not the sample data, the initial dataset is still called "sample
data."

When you load new parcellations, you have the option to select "create new dataset."
If you do, the currently selected dataset is ignored and instead a new dataset will
be created in a new window.  Other than being in a new window that has a different
shape, this dataset functions exactly the same as the sample dataset.

When a dataset window is closed, the dataset is not deleted from cvu.  cvu is still
keeping track of the state of that visualization and the data itself.  To delete
the dataset, open "manage views", select the dataset from the table at left,
and click delete. The "Sample data" dataset that lives on the main GUI cannot be
deleted, but you can load a new parcellation and/or matrix over the data that it
contains.

### custom parcellations and surfaces

cvu uses freesurfer surfaces to create the surface meshes and freesurfer 
annotations (clusterings of label files) to position the cortical nodes.  By 
default, the program uses the fsaverage5 brain for all the node locations and 
the pial surface for display.  However, it is possible to use other surfaces and
other brain registrations.  The most likely use of other brain registrations is 
for clinical data; it may be of interest to visualize the connectivity and node 
locations on the brain of a patient with a lesion, for instance.  Users familiar
with freesurfer will find it straightforward to specify this morphology by 
specifying SUBJECT and SUBJECTS_DIR. The parcellation must be encoded as an 
annotation (.annot) file.  There are other surfaces that may be used as opposed
to the pial.  The orig and white surfaces (generated by freesurfer) are ok, but 
the inflated surface doesn't display properly because its hemispheres are 
centered differently.  This makes it unsuitable for visualizing interhemispheric
connections.  I strongly advise against using custom surfaces because getting 
them to display in the right place is more trouble than it is worth.

## circle plot labels

The circle plot is designed to be readable.  As such, in high resolution 
parcellations, many labels must be omitted from the plot in order to make it 
actually be readable.  This is inescapable, but this behavior is undesirable if 
you are interested in a particular region and would like to create a figure that
helps to visualize that region specifically.  Such a figure is not useful if 
the region of interest is not even labeled.  In this case, you can specify a 
number of regions that are required to be among those labeled on the plot, by 
pressing the "force display of ROIs" button from the load adjmat menu.  You may 
only make this specification prior to loading the connectivity data (e.g. the 
adjacency matrix). Doing this will relax the spatial restrictions slightly,
but it is possible that this operation may fail (imagine the extreme case in
which the user specified that every region must be labeled).  If cvu cannot
figure out how to spatially organize all of the labels that are required, it
will just fail with an error message.  This has never actually happened to me
in practice except when I was explicitly testing this functionality.

Regardless of which labels are omitted from the text, mousing over a
region will display a tooltip containing that region.
