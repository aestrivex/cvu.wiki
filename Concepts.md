# ordering files

This information is described within the [[Getting started]] tutorial, but as it is somewhat complex it is reproduced here as a more technical reference that explains the details of how ordering files are used and the program's behavior.

Ordering files are text files that contain entries with region names such as `lh_frontalpole_2`.

**All ordering files must have entries that look like this, with a hemisphere and an underscore before the region name. All entries in ordering files are case insensitive.**

There are two types of ordering files. These are *visualization* ordering files, which refer to the intended order of ROIs present in the visualization and are specified when loading a parcellation, and *matrix* ordering files, which refer to the order of ROIs as they actually are in the matrix and are specified when loading a matrix. These ordering files have slightly different semantics, as descibed below.

###Visualization ordering files

**Every entry in a visualization ordering file should correspond either to a label present in the annotation file for the parcellation, or to a known subcortical structure.** If it is anything else, it will be ignored and print a warning to the console (except in quiet mode), unless the entry is the special keyword `delete` in which case no warning will be printed.

Annotation files are specific to a single hemisphere, and have labels with names like `frontalpole_2`.  The inclusion hemisphere in the ordering file is thus needed because many of the labels will overlap (MNE python takes care of this by appending the hemisphere to the label name). Each label in the annotation that does not correspond to an entry in the visualization ordering file will not be used in the parcellation, and when the annotation is loaded a warning will be printed to the console stating that the label was not used (except in quiet mode).

Subcortical structures are specified a little differently. In this case, a segmentation file (located at `${SUBJECTS_DIR}/${SUBJECT}/mri/aseg.mgz` will be used in order to find the locations of the structures. Due to the nature of the segmentation, only certain accepted keywords are considered valid subcortical structures. They are as follows:

* `*h_hippocampus`
* `*h_amygdala`
* `*h_thalamus`
* `*h_caudate`
* `*h_putamen`
* `*h_pallidum` or `*h_globus_pallidus`
* `*h_insula`
* `*h_nucleus_accumbens` or `*h_accumbens` or `*h_accumbens_area`

These keywords will *automatically* be translated into subcortical structures when they appear in a visualization ordering file. If the segmentation file does not exist and one of these structures is specified in the visualization ordering, the operation will return an error.

###Matrix ordering files

Matrix ordering files specify the order of ROIs within a matrix.  When a parcellation is loaded successfully, the `labnam` attribute of the corresponding dataset is populated with the names of items in the parcellation that were successfully used. Each entry in the matrix ordering file must locate a corresponding entry in the `labnam` attribute -- unless that entry is the keyword `delete`. If an entry is not found in the parcellation currently loaded in the program, an error will be returned.

If an entry is `delete`, it denotes that the entry in the matrix is not in the parcellation and should be skipped (unless the `ignore deletes` option is selected, in which case it is ignored but does not cause a row of the matrix to be skipped). The presence of any delete entries (except with `ignore deletes`) requires that the matrix be of larger size than the parcellation.

Matrix ordering files can be used for node-specific scalars or community affiliation vectors as well.

###Tips about ordering files

In practice there are a few convenient behaviors of these semantics, with the intention that you should be able to widely reuse ordering files for a particular parcellation.

The most inconvenient feature is that each entry in an ordering file except delete must correspond to an ROI in the parcellation. For instance, if your ordering file contained an entry `fishblag`, and you tried to use this file as both a visualization and matrix file, it would fail, because visualization order prints a warning and ignores this entry, while in a matrix ordering it would fail to find the corresponding entry in the parcellation. These same semantics would apply if your ordering file contained an incorrect entry such as, say, `lh_fronatlpole` (note the misspelling).

This considerable inconvenience aside, there are two very good features about ordering file semantics.

1. You can use the same ordering file for both visualization and matrix order, just to get rid of unwanted regions such as `lh_unknown` from Freesurfer's aparc or the lausanne parcellations that are automatically inserted into the matrix by tools that operate on annotations (such as `mri_segstats`).
2. You can create a matrix in a convenient order to compute (such as alphabetical order), but display the data in a more principled order that has something to do with the spatial organization and/or other properties of the ROIs themselves. cvu comes with adaptations of the lausanne and Freesurfer aparc organized into "cmp order." This order is named after the connectomemapper, which uses a principled ordering that starts at frontal pole, and proceeds to wrap around the brain in a circle, proceeding to motor cortex, parietal cortex, occipital areas, and temporal areas before finishing near temporal pole. This is not necessarily the best ordering, but it is a start (see the tutorial in [[Getting started]] for a demonstration).

# Datasets and View manager

cvu is divided into multiple ''datasets.'' A dataset consists of a parcellation, a matrix, and all the settings and metadata that apply to the current visualizations described by that dataset. When the program starts, only one dataset is shown.  It is called `sample data`. This is true even if command line arguments were used to load some data other than the sample data upon loading the program.

Each operation in almost every window operates on a specific dataset. The dataset it refers to is selected using a drop down menu (that is initially populated with only the sample dataset). Different data can be loaded on top of each dataset -- for example, you can start the program with the normal sample data, and then load some other parcellation and matrix without creating a new dataset. In this case, you have replaced the sample dataset -- but it is still called "sample dataset". You can rename this or any other dataset in the `manage views` dialog by clicking on the entry with the dataset name.

When you load new parcellations, you have the option to select "new dataset." If you do, a new window will be spawned containing the new dataset and program control will proceed as normally. The program now is keeping track of multiple datasets, and different dialogs should be able to operate on different datasets arbitrarily based on the drop down menus. Each menu keeps track of what dataset it refers to separately, so make sure to adjust these before applying operations (this is quite annoying, and I will definitely try to improve it at some point but it works currently and I have other priorities in development).

I suggest loading data on top of the sample dataset unless you have multiple matrices you would like to specifically visually compare, because otherwise it is pretty easy to get lost and perform operations on the wrong dataset.

Note also that closing a window does not cause cvu to lose track of a dataset. You can still reopen that dataset in the view manager, and it will pop up in a new window. In order to cause cvu to really forget a dataset, you have to delete it from the view manager (or quit the program).



# fsaverage5 or subject-specific morphology?

Most of the time individual morphology is not necessary to show in cvu nor is it relevant to visualizing the network. In fact, it can be (slightly) detrimental to performance because the average brain fsaverage5 which is used by default is heavily and has an order of magnitude fewer vertices to encode.  For this reason, unless there is a specific reason to do so, I recommend using fsaverage5 for most network and not
subject brains.

One exception is when you wish to use cvu to visualize tractography. In this case, you will need to use the subject's individual morphology. See [[tractography|Other features#tractography]] for more details.

If you are using a customized parcellation other than the Lausanne parcellations (see [[Strategies for parcellating and matrix creation]]), you might need to morph this parcellation to fsaverage5 using freesurfer, using either a slower process of `mri_label2label` and `mris_label2annotation` or using `mris_ca_label` with the parcellation atlas directly on the fsaverage5 brain. You only have to do this once, but it is a long and annoying process. So, use of individual subject morphology in order to not do that, is also a pretty good reason.
