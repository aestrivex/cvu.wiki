Open a cvu instance and type in the command:

`self.controller.ds_orig.opts.activation_map.cmap='autumn'`

You've just changed the color scheme of the connections shown on the glass brain. This is the essence of scripting in cvu -- using the power of code to do things for you quickly, without navigating through menus.


In addition to doing interactive scripting inside the program shell, you can additionally write scripts beforehand to set up an interactive scene and/or produce figures in batch. To do this, you can invoke CVU with the `--script` command line argument, as in `./run --script path/to/script.txt`. You can also call the script directly in CVU's python shell, by typing `script('path/to/script.txt')`.

(Note that both modes of batch scripting execute scripts by `eval`ing the contents of the file they are provided with `path/to/cvu/cvu` as the default working directory. This means that scripts will always run in the context of the `CVUGui` object and have access to program internals. Consequently, it also means that the scripting features can do anything a python process can do and offer no security whatsoever. Incorrectly written scripts will typically dump their errors to console.)



### Design

The GUI is comprised primarily of several `viewports` and a `controller`. The viewports show the three different views -- 3D Brain, Matrix, and Circle views -- of the network. Each viewport is connected to a dataview that is attached to the dataset. These dataviews are called `dv_3d`, `dv_mat`, and `dv_circ`, respectively, for the 3D Brain, Matrix, and Circle views.

The controller, which is called `controller` manages multiple datasets. A dataset is a data structure that holds a brain network and all of its resident attributes, such as the adjacency matrix, dataviews, and network statistics. There is only one controller, and all of the datasets shown in the program are contained inside of it.

CVU can show any number of datasets on the screen at a time. One dataset -- is shown in the main GUI window from the time the program starts. Other datasets can be created by loading new data, which will be shown in different windows.

To access a dataset you must go through the controller. To access the dataset on the main GUI window, you can use `self.controller.ds_orig`. To access any other dataset, you must know the name of the dataset (which is specified at data creation and can be changed in the controller), and you will access it as `self.controller.ds_instances[name]`.


#### Some important attributes of dataviews

Many of the interesting things you can do with scripting involve adjusting the actual parameters of the
underlying visualizations, especially in the 3D mayavi scene. Here is a brief description of the attributes (which can all be edited directly) of what goes on in the Dataview objects:

* `dv_3d.syrf_lh` and `dv_3d.syrf_rh` are Mayavi surface objects representing brain surfaces created with `mlab.triangular_mesh`
* `dv_3d.nodes_lh` and `dv_3d.nodes_rh` are Mayavi glyph objects representing ROI nodes created with `mlab.points3d`
* `dv_3d.vectors` is a Mayavi vectors object representing the connections, created with `mlab.vector_scatter -> mlab.pipeline.threshold -> mlab.pipeline.vectors`

* `dv_circ.circ` is a matplotlib/pylab figure
* `dv_circ.circ_data` is a list of matplotlib Patches. The first min(n*(n-1)/2, max_edges) patches represent connections, while the last n patches represent the nodes of the network.

### Scripting helpers

There are two helper functions in the global namespace designed to facilitate scripting:

<dl class="function">
<dt id="cvu.load_parc">
<tt class="descclassname">cvu.</tt><tt class="descname">load_parc</tt><big>(</big><em>parcellation</em>, <em>ordering</em>, <em>new_dataset=False</em>, <em>dataset_name=None</em>, <em>dataset=None</em>, <em>subjects_dir='.'</em>, <em>subject='fsavg5'</em>, <em>surface_type='pial'</em><big>)</big><a class="headerlink" href="#cvu.load_parc" title="Permalink to this definition">¶</a></dt>
<dd><p>Loads a parcellation, either onto a dataset or creating a new dataset.
This function is a scripting helper. In other words,
instead of clicking on the GUI or simulating button presses, this
function is provided for scripting purposes to just simulate the
process of loading a parcellation.</p>
<table class="docutils field-list" frame="void" rules="none">
<col class="field-name" />
<col class="field-body" />
<tbody valign="top">
<tr class="field-odd field"><th class="field-name">Parameters :</th><td class="field-body"><p class="first"><strong>parcellation</strong> : str</p>
<blockquote>
<div><p>The parcellation name. For instance, if your parcellation&#8217;s annotation
files are called lh.aparc.annot, the parcellation name is &#8216;aparc&#8217;.
Similarly if the annotation file is called lh.aparc.gii, enter &#8216;aparc&#8217;.</p>
</div></blockquote>
<p><strong>ordering</strong> : str | list(str)</p>
<blockquote>
<div><p>The name of a text file containing the parcellation ordering.
Alternately, a list of label names.</p>
</div></blockquote>
<p><strong>new_dataset</strong> : bool</p>
<blockquote>
<div><p>If True, spawns a new dataset instead of placing the parcellation on
an existing dataset. Default value is False.</p>
</div></blockquote>
<p><strong>dataset_name</strong> : str | None</p>
<blockquote>
<div><p>Required if and only if new_dataset is True.
If new_dataset is True, specifies the name of the new dataset.
Otherwise, has no effect.</p>
</div></blockquote>
<p><strong>dataset</strong> : instance(cvu.dataset.Dataset) | None</p>
<blockquote>
<div><p>Required if and only if new_dataset is False.
If new_dataset is False, specifies the dataset onto which to load this
parcellation. If new_dataset is True, has no effect.</p>
</div></blockquote>
<p><strong>subjects_dir</strong> : str</p>
<blockquote>
<div><p>The superordinate directory used to load the annotation, surface,
and segmentation files at $SUBJECTS_DIR/$SUBJECT/{surf|label|mri}/* .
The default value is &#8216;.&#8217;, the current working directory. Under
normal circumstances this is the working directory relative to cvu&#8217;s
main.py file, which is /path/to/cvu/cvu.</p>
</div></blockquote>
<p><strong>subject</strong> : str</p>
<blockquote>
<div><p>The subject name used to load the annotation, surface, and segmentation
files at $SUBJECTS_DIR/$SUBJECT/{surf|label|mri}/*
The default value is &#8216;fsavg5&#8217;. Some files for fsavg5 are provided in
the cvu installation.</p>
</div></blockquote>
<p><strong>surface_type</strong> :</p>
<blockquote>
<div><p>The surface to load. The default value is &#8216;pial&#8217;.</p>
</div></blockquote>
</td>
</tr>
<tr class="field-even field"><th class="field-name">Returns :</th><td class="field-body"><p class="first"><strong>dataset</strong> : instance(cvu.dataset.Dataset)</p>
<blockquote class="last">
<div><p>The instance of the dataset now holding this parcellation. Helpful
if new_dataset is True.</p>
</div></blockquote>
</td>
</tr>
</tbody>
</table>
</dd></dl>

<dl class="function">
<dt id="cvu.load_adj">
<tt class="descclassname">cvu.</tt><tt class="descname">load_adj</tt><big>(</big><em>matrix</em>, <em>dataset</em>, <em>ordering=None</em>, <em>ignore_deletes=False</em>, <em>max_edges=0</em>, <em>field_name=None</em>, <em>required_rois=</em><span class="optional">[</span><span class="optional">]</span>, <em>suppress_extra_rois=False</em><big>)</big><a class="headerlink" href="#cvu.load_adj" title="Permalink to this definition">¶</a></dt>
<dd><p>Loads a matrix. This function is a scripting helper. In other words,
instead of clicking on the GUI or simulating button presses, this
function is provided for scripting purposes to just simulate the
process of loading a matrix into a dataset.</p>
<table class="docutils field-list" frame="void" rules="none">
<col class="field-name" />
<col class="field-body" />
<tbody valign="top">
<tr class="field-odd field"><th class="field-name">Parameters :</th><td class="field-body"><p class="first"><strong>matrix</strong> : str | instance(np.ndarray)</p>
<blockquote>
<div><p>Filename of an adjacency matrix in a supported format (numpy, matlab,
or plaintext). Can also be a numpy matrix.</p>
</div></blockquote>
<p><strong>dataset</strong> : instance(cvu.dataset.Dataset)</p>
<blockquote>
<div><p>The dataset into which to place this adjacency matrix</p>
</div></blockquote>
<p><strong>ordering</strong> : None | str | list(str)</p>
<blockquote>
<div><p>Filename of an ordering file describing the matrix order. Default
value is None. If None, matrix is assumed to be in parcellation order.
Can just be a list of label names.</p>
</div></blockquote>
<p><strong>ignore_deletes</strong> : bool</p>
<blockquote>
<div><p>If True, &#8216;delete&#8217; entries in the ordering file are ignored.
Default value is False.</p>
</div></blockquote>
<p><strong>max_edges</strong> : int</p>
<blockquote>
<div><p>Default 0. Leave as default or see wiki documentation.</p>
</div></blockquote>
<p><strong>field_name</strong> : None | str</p>
<blockquote>
<div><p>Needed to tell the field name of a matlab matrix. Required for
matlab matrices, otherwise ignored</p>
</div></blockquote>
<p><strong>required_rois</strong> : list(str)</p>
<blockquote>
<div><p>A list of ROIs whose labels must be shown in the circle plot.
The default value is the empty list, signifying no restrictions.</p>
</div></blockquote>
<p><strong>suppress_extra_rois</strong> : bool</p>
<blockquote class="last">
<div><p>If true, only the ROIs in required_rois are shown on the circle
plot.</p>
</div></blockquote>
</td>
</tr>
</tbody>
</table>
</dd></dl>

### Examples of automated scripts

The integration tests included in the development version of cvu make use of the automated scripting mode. Many of these tests simulate many menu interactions in order to test the GUIs -- that is, directly inserting information into the GUI and asking the GUI events like button presses. However, it is usually possible to bypass the menu interactions and make calls to the controller and the datasets directly (it should almost never be necessary to access the viewports that those datasets use from the controller).

Most of the following examples come from the integration tests. However, both a menu-intensive and non-menu-intensive version of each script is shown.

###### Load sample data from 3 different modalities (with scripting shortcuts)
```
fmri_ds = load_parc('laus125', 'orders/laus125_cmp.txt', new_dataset=True, 
    dataset_name='fMRI network')
gqi_ds = load_parc('laus125', 'orders/laus125_cmp.txt', new_dataset=True, 
    dataset_name='Generalized Q-space Imaging network')
meg_ds = load_parc('laus125', 'orders/laus125_cmp.txt', new_dataset=True, 
    dataset_name='MEG synchronization likelihood network')

#fMRI sample dataset is already in CMP ordering, no ordering arguments needed
load_adj('data/sample_fmri.npy', fmri_ds)

#GQI sample dataset is already in CMP ordering, no ordering arguments needed
load_adj('data/sample_gqi.npy', gqi_ds)

#MEG sample dataset is in alphabetical ordering
load_adj('data/sample_meg.npy', meg_ds, ordering='orders/laus125_alph.txt',
    ignore_deletes=True)
```

###### Load sample data from 3 different modalities (with manual menu interactions)
```
#create the fMRI dataset
self.parcellation_chooser_window.ctl.new_dataset=True
self.parcellation_chooser_window.ctl.parcellation_name='laus125'
self.parcellation_chooser_window.ctl.labelnames_file='orders/laus125_cmp.txt'
self.parcellation_chooser_window.ctl.new_dataset_name='fMRI network'
self.parcellation_chooser_window.finished=True
self.parcellation_chooser_window.notify=True

#create the GQI dataset. Most parameters in the window are left unchanged.
self.parcellation_chooser_window.ctl.new_dataset_name=('Generalized Q-Space '
    'Imaging network')
self.parcellation_chooser_window.notify=True

#create the MEG dataset. Most parameters in the window are left unchanged.
self.parcellation_chooser_window.ctl.new_dataset_name=('MEG synchronization '
    'likelihood network')
self.parcellation_chooser_window.notify=True

#load the fMRI data into the fMRI dataset
self.adjmat_chooser_window._current_dataset_list = [
    self.controller.ds_instances['fMRI network']]
self.adjmat_chooser_window.ctl.adjmat='data/sample_fmri.npy'
#parcellation and matrix orderings are the same so we leave the ordering blank
self.adjmat_chooser_window.ctl.adjmat_order=''
self.adjmat_chooser_window.finished=True
self.adjmat_chooser_window.notify=True


#load the fMRI data into the fMRI dataset
self.adjmat_chooser_window._current_dataset_list = [
    self.controller.ds_instances['Generalized Q-Space Imaging network']]
self.adjmat_chooser_window.ctl.adjmat='data/sample_gqi.npy'
# we leave the ordering information the same
self.adjmat_chooser_window.notify=True


#load the fMRI data into the fMRI dataset
self.adjmat_chooser_window._current_dataset_list = [
    self.controller.ds_instances['MEG synchronization likelihood network']] 
self.adjmat_chooser_window.ctl.adjmat='data/sample_gqi.npy'
#this matrix is in alphabetical ordering so we need to adjust it
self.adjmat_chooser_window.ctl.adjmat_order='orders/laus125_alph.txt'
self.adjmat_chooser_window.ctl.ignore_deletes=True
self.adjmat_chooser_window.notify=True
```