What this tutorial will describe is
* 1. How to morph the Lausanne parcellations to a subject's brain.
* 2. Briefly, some methods of analyzing data to extract connectivity from multiple modalities.
* 3. A few assumptions cvu makes about parcellations.

If you want to use your data to analyze connectivity, but do not know how to systematically generate ROIs, I strongly recommend using one of the Lausanne parcellations as described in (Cammoun et al. 2012). Here are some reasons why:
* These parcellations exist on several resolutions: parcellations exist for 66, 133, 241, 483, and 998 nodes. One of these scales is likely to be appropriate for your analysis.
* They come with cvu and its pretty easy to extract many types of data to these parcellations -- especially fMRI data analyzed with FSFAST.
* Making your own parcellation is very hard.

Nonetheless, these parcellations have limitations, and some research questions might require the use of even finer parcellations, or those based on functional rather than anatomical schemes. If you must use some other parcellation, look at the last section of this tutorial.

## Using the Lausanne parcellations

There are a few ways I know of to register a parcellation (represented as labels inside an annotation file) to a subject's brain.
* 1. Morph the parcellation to the subject label-by-label from an average brain such as fsaverage5. Extract the annotation to labels with `mri_annotation2label` and then morph each of the labels individually to your subject's cortical surface with `mri_label2label`. This method is a bit inefficient and requires some simple scripting but it works. Because of its simplicity this is the method I recommend. cvu comes with an annotation of each of the Lausanne parcellations registered to the fsaverage5 brain that you can use. 

Note: Most analysis software will actually prefer that you use labels (or volumes derived from labels) to define your ROIs. However, if you need annotations defined in the subject space, I strongly recommend not trying to mess around with the freesurfer tools (e.g. `mris_label2annot`). That program constructs the annotation using a color table as a reference point and makes various assumptions about the parcellations which in my experience are often violated, such as that the 0th indexed ROI is "unknown" or otherwise a useless, undesired ROI. Instead of using `mris_label2annot` I recommend using `write_annot` in MNE Python. One reason that you might need the annotations is to visualize subject surfaces in subject space rather than fsaverage5 space.

* 2. Use a probabilistic atlas to create the label files using `mris_ca_label` and `mris_ca_train`. This is what the connectomemapper does. There is a limit to how many labels can be stored in an atlas, and so the `laus500` parcellation with 998 cortical regions is represented as three atlases. Converting the labels that result from label files to one annotation is slightly problematic because the result has holes in it and needs to be adjusted manually (at least, our lab has not figured out how to do it and connectomemapper ignores this problem by operating on the label files alone). In addition, the probabilistic atlas method takes a long time and does not seem to work any better than morphing from fsaverage5. For these reasons, I do not recommend this method.
* 3. Recalculate the parcellation from scratch using the methods described in (Cammoun et al. 2012). For the Lausanne parcellations, this is unrealistic. For other parcellations that are based on tesselations of icosahedrons, or other similar geometric and not necessarily cytoarchitectonic measures, calculating the parcellation for each subject individually may be more reasonable.

## Using parcellations -- software and concepts

Broadly, as far as the use of parcellations are concerned, there are two broad methods of connectivity calculation, that differ between structural and functional connectivity.

In structural connectivity, the objective is typically to employ a tract or fiber counting scheme, where the number of tracts from the seed to target region is counted and normalized by the ROIs' sizes and distance. To do this, the regions will generally need to be represented as volumes. In diffusion imaging, it is generally more convenient to represent these ROIs as volumes in the diffusion space, than to represent the diffusion tensors, ODFs, or tracts in anatomical space.

Connectomemapper will natively create labels for the Lausanne parcellation and register them to the B0 space. Tractography done using FSL `bedpostx` or `qboot` can be analyzed with classification targets using `probtrackx`, which requires a linear registration to between the anatomical space in which the ROIs are defined, but the ROIs can be left as a surface if desired (I have not tried using surface ROIs myself in probtrackx, but a colleague of mine reported that it is too computationally expensive to be very useful). `DSI Studio` is an excellent program which requires the user to provide a nonoverlapping ROIs in a volume in the B0 space. To do this, I wrote a simple script to extract each ROI to a volume on the white matter boundary, linearly register each ROI (in volume) to the diffusion space, calculate its center of mass, and then fix the problem of overlapping ROIs by assigning each voxel on the white matter surface to the ROI with the closest center of mass (picking randomly in case of a tie).

In functional connectivity using EEG, MEG, fMRI, or a variety of other possible methods such as fNIRS, ECoG, and others, there are a variety of statistical methods for examining codependencies and correlations between timeseries. The objective in calculating connectivity for these modalities is to extract the average signal corresponding to the ROIs (typically using surface-based analysis, but voxel-based analysis is also a possibility) and then perform correlational and/or spectral and/or effective connectivity calculations on these timeseries. The choice of calculation is up to you.

There are many tools that will support calculation of connectivity directly from label or annotation files, including `mri_segstats` and `MNE python`.  If you have suggestions for other software packages -- especially those that do (surface-based) functional connectivity in fMRI very easily -- please send them to me and I'll be happy to feature them here.

## Using your own parcellations

If you create your own parcellations, there are a few things that you probably weren't going to try anyway to keep in mind.

* multi-hemisphere parcellations of any sort are not allowed. I think that it may be possible to represent multi-hemisphere parcellations with GIFTI and I don't know what happens if you tried to save multi-hemisphere data using MNE python (which doesnt use GIFTI). In any case, it won't work.
* ROI names must be unique. I am pretty sure this is not strictly enforced; annotations will allow you to create any arbitrary sequences of characters as their names and won't mind because the color table entry is what uniquely defines an ROI (using `mri_annotation2label` anyway). But if you do it, CVU won't be happy.
* Parcellations do not have to have full brain coverage to work in CVU. In fact ROIs can have as few as 1 vertex. The only consequence of this is that projecting values at each ROI onto the surface does not work well. But if the *only* reason for the parcellation to exist is as a visualization tool (rather than as a tool to extract the data), then this is usually ok.