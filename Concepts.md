# ordering files

# Ordering files

See main article at [[Ordering files]]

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
