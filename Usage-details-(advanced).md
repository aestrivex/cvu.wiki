This page is a somewhat disjointed smattering of documentation about how the program runs. Most of the details here document features and design choices for how to do data representation that may not be immediately obvious. Some of these features -- mainly handling of max edges and thresholding -- have a considerable effect on the program behavior and performance.

## Command line arguments

In order to display connectivity from your data, cvu requires three things:

* A Freesurfer parcellation (freesurfer .annot files, GIFTI support coming soon)
* An ordering file (a text file with ROI names)
* A matrix (common matrix formats such as .npy, .mat, or .txt)

The recommended program operation is to run the program with no arguments. That way, the program will automatically display some sample data and you will be able to specify all of these items via the GUI (see [[Getting Started]]).

However, it is also possible to load these arguments, and more, using the command line.


* `-d greg, --subjects-dir=greg` The location of SUBJECTS_DIR, which is used to determine the location of the annotation, surface, and segmentation files, as well as any files used to register the diffusion to anatomical space with tractography. The default value of this argument is `path_to_cvu/cvu`, which is meant to be used with fsaverage5. If you specify this argument, you will also have to provide a parcellation, surface, and subject name, along with an appropriate ordering file (specifying visualization order, but you can also optionally specify adjmat order: see [[Getting Started]]), along with an appropriate adjacency matrix.
* `-p greg, --parc=greg` The parcellation stem. The parcellations will be located at `${SUBJECTS_DIR}/label/lh.greg.annot` and `${SUBJECTS_DIR}/label/rh.greg.annot` (freesurfer format). If these files do not exist, `${SUBJECTS_DIR}/label/*h.greg.gii` (GIFTI format) will be checked.  The default value of this argument is `sparc`, a custom parcellation for the sample data. If this argument is provided to the command line, you will have to provide at least an ordering file and an appropriate adjacency matrix.
* `-s greg --surf=greg` The surface type to be used. The surfaces will be located at `${SUBJECTS_DIR}/surf/lh.greg` and `${SUBJECTS_DIR}/surf/rh.greg` (freesurfer format). If these files do not exist, `${SUBJECTS_DIR}/surf/lh.greg.gii` and `${SUBJECTS_DIR}/surf/rh.greg.gii` (GIFTI format) will be checked. The default value of this argument is `pial`. You could safely change this to an appropriate surface, such as `white`, without specifying additional arguments. Using the `inflated` surface is not recommended, but is okay for visualizing just a single hemisphere.
* `-o greg.txt, --order=greg.txt` Location of the ordering file. This ordering file specifies visualization (or parcellation) order, not matrix order (see [[Getting Started]]).  You should make sure this ordering file corresponds to your choice of parcellation and matrix.  The default value is an ordering
file consisting of the entries of the `sparc` parcellation in alphabetical order.
* `-a greg.mat, --adjmat=greg.mat` Location of the adjacency matrix. The default value is the sample data, a 138x138 matrix registered to the `sparc` parcellation.
* `--adj-order greg.txt` Location of a second ordering file used to specify the matrix order of the provided matrix. The default value is None.
* `-q` Quiet, turns off some of the messages that are printed to the console during program operation. Does
not affect the errors shown in the GUI.
* `-v` Verbose (currently does nothing)
* `--max-edges 46000` Discards all but the strongest ~46000 connections.  See the section on max edges below
* `-h --help` Display a description of the allowed arguments.
* `--script test_script.txt` Runs a script. See [[Scripting]]

It is important to note that, **everything you can do using the command line, you can also do from within
the GUI.** The only exceptions are for a few operations that only have an effect on the console. Running an external script can be done within the program, but also from the command line. Verbosity or quietness level also only affects the console output, and you cannot adjust it from the GUI, but this is mostly useful only for purposes of debugging.


There is only one thing you can do in the command line that cannot also be done
in the GUI: specify the verbosity level.  This does not affect anything except
how much infomation is printed to stdout or stderr.

## max-edges and thresholds

A little bit of explanation is required to understand the purpose of the 
`max edges` option, which can be specified on the command line or upon loading an adjacency matrix from within the GUI.

When the number of connections is very large, several things happen. One result is that the visualization becomes cluttered and uninformative -- there are so many connections that it is impossible to see anything or usefully make sense of the data. The point at which the data becomes too cluttered and nothing can be seen depends on the strength distribution of the network, but in most situations it becomes very difficult to make sense of a visualization with more than between 1000-5000 connections.

Another problem has to do purely with performance. When cvu has to repeatedly process a very large number of connections, it can become very slow -- so slow that the program becomes pretty much unusable. The bottleneck is actually not the 3D brain (which handles large numbers of connections efficiently by storing them all in the same object) but the circle plot. Each edge in the 3D brain is representing by having a few matrices that are slightly larger than they were before that represent the vector and the nodes connected by the edge. Each edge in the circle plot is represnted with its own path object, which is costly. Disabling rendering of the circle plot is one solution that can alleviate this problem, but doing that is always up to the user. Realistically, at around roughly 40000 connections the program is much too slow to use if the circle plot rendering is enabled.

Addressing these two different problems requires different approaches. The first problem is a *visualization* problem, which can be fixed by adjusting the number of connections that are shown on the screen at any one time. The user can adjust this by modifying the threshold.

The second problem is a *technical* problem. Because the visualization problem typically supersedes the technical problem, the strategy cvu uses is to throttle the number of edges that the program is willing to process/store at all, such that any edges beyond the N largest edges (where N is the max edges parameter) are completely ignored and can't be recovered without reloading the matrix. Again, the user has control over this parameter, but in a way that is a little less interactive.

###Thresholds
There are two types of thresholds, only one of which is active at any given time. These are a proportional threshold and an absolute threshold. When the program is first started, the threshold type that is chosen initially is the proportional threshold, which has an initial value of .95. This means that 95% of the connections are not currently displayed. For sparse datasets, such as diffusion data where many entries are zero, this offers a poor visualization with only a few connections. In a future release cvu will automatically try to adjust this parameter upon loading a matrix, such that between 500 and 1000 connections are always shown regardless of what proprtion of edges this is, but this isn't done quite yet.

The absolute threshold allows you to specify a specific cutoff point, such that all connections with a value greater than the threshold are shown. This depends on the nature of the connectivity data, which can be anything. For instance, phase-locking value data ranges between 0 and 1, so an appropriate threshold might be 0.1. But other types of data might have different or potentially unbounded ranges. It is up to the user to specify a threshold of an appropriate quantity to use this option, which is never enabled by default. As a rule, I would use proportional thresholds for most purposes (including general exploration of the data), and absolute thresholds for the generation of statistics and figures for which precision is important.

###Max edges
When max edges is 0, or left unspecified on the command line (in this case it defaults to 0), cvu takes this as a placeholder default value and actually discards all but the 20,000 largest edges. These discarded edges are completely gone; they are not used for visualization, they are not used for calculating network statistics or modular structure (which requires the user to further specify a threshold), they are just gone. The only way to get them back is to reload the matrix with a higher value of `max edges`.

Note that the number 20,000 is not exact. This number is an approximation. Suppose that you had 5 edges tied for 20,000th place, how would you choose one? You might assume it doesn't really matter which one you choose -- and if you have 5 edges, you'd be right. But suppose you had 5,000 or 35,000 edges tied for 20,000th place -- in this case it is a big deal. Whether or not it is a big deal, cvu handles this edge case as follows: all of the edges in the tied position are included, so that the 20,000 largest edges are actually the 20,005 largest edges. No big deal, from a performance perspective.

However, what if the number of edges tied for 20,000th place is 35,000? This is actually not unrealistic, I have had it happen in real data with the following parameters -- suppose you had a parcellation with around 40,000 possible edges but the matrix only had 5,000 data points. In this case, a huge number of edges with value 0 would be tied at the cutoff, that actually aren't needed and you wouldn't ever want to visualize. cvu handles this as follows: if the number of edges that are tied exceeds 200, instead of being kept, they are all thrown away instead. This will work in most situations, but it is possible to run into a matrix where this happens to be the wrong value. If that is true, you could adjust this behavior by simply increasing the value of `max edges`.

There may be purposes for which users want to work with far more connections than I have envisioned.  There are two reasons I can imagine to do that: generation of extremely high-resolution images, or calculation of graph statistics on high-resolution data. For the latter purpose, it is often probably easier to calculate the graph statistics oneself using a standalone script and libraries such as bctpy, and then if visualization is desired, to load the result into cvu.

**IMPORTANT TL;DR: If you do nothing, and ignore max-edges whenever you load data, only the 20000 strongest connections will be displayed!**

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
