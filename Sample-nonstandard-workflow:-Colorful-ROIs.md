In this tutorial, I describe some scripting that I did inside CVU in order to generate a figure for a real paper.

Our group used MEG to examine synchrony between cortical regions in a task based study. This tutorial is about visualizing the ROIs themselves. We had a small number of ROIs that were central to our hypotheses, and we simply wanted to show their spatial extents.

One of these regions was defined using a functional localizer task for each subject. It consisted of several vertices that were most activated in the brain in response to this task. Each of the other regions is a frontal region from the Destrieux (aparc.a2009s) atlas.

I could have written a standalone script to do this using mne-python or pysurfer to load the surfaces and colored in all the vertices manually. However, this would have been unnecessary work in my case because cvu does a considerable amount of this task for me. Specifically, it loads the surface in mayavi and defines vertices corresponding to the ROIs.


I wanted to use the inflated surface for my visualization, which is usually a bad choice for network visualizations.  However, I was not interested in a network visualization.

I also wrote an ordering file corresponding to the specific regions I wanted from the aparc2009 atlas. This file only had 9 entries in it. They are:

```
rh_G_and_S_frontomargin
rh_G_pariet_inf-Supramar
rh_Lat_Fis-ant-Vertical
rh_S_front_inf
rh_S_front_middle
rh_S_front_sup
rh_S_orbital_lateral
rh_S_precentral-inf-part
rh_S_precentral-sup-part
```

This does not span the entire surface, but it does not matter, cvu will allow such [[degenerate parcellations|Creating degenerate annotations from volume based parcellations]].

I loaded these ROIs onto the inflated surface:

![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_1.png)
![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_2.png)

I wanted each region to be shown on the surface in a different color. It would be possible to do this in a variety of ways -- including by creating a numpy file with the desired scalars and loading them into the dataset.

However, instead I changed the data directly:
`self.controller.ds_orig.node_scalars.update({'data':range(1,10)})`

This accesses the scalars on the sample dataset. Specifically, it creates the scalar set called `data`.

I clicked on `Show scalars` and set `data` to show as the surface color:
![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_3.png)

Then I adjusted the display options to make the visualization more reasonable.

![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_4.png)

At this pointed I started [[scripting]]. I did not use the scripting feature because it wasn't written back then, but that is what I would do now to do this workflow.  Instead at the time I entered my commands in the interactive shell. 

I wanted to visualize the sulcal and gyral curvature on the figure. cvu does not do this, but I know of a library that uses mayavi which does do this: pysurfer.

```
import surfer
surf=surfer.Surface( 'SUBJECT_020', 'rh', 'inflated', subjects_dir = < dir > )
    # i used my subject's number here, but those of you following the tutorial could use fsavg5. 
    # i have provided curvature files for fsaverage5.
    # you can likewise use '.' for subjects_dir
surf.load_curvature()
curv=surf.bin_curv
```

Now, I just reuse the vertices of interest that cvu has conveniently computed for me. I take the scalar values, which are nonzero for the ROIs I want and zero for all other vertices right now, and manipulate them before feeding them back to the visualization.

```
old_scalars = self.controller.ds_orig.dv_3d.syrf_rh.mlab_source.scalars

new_scalars=curv.copy()
new_scalars*=10     #Curvature entries are now 0 and 10 instead of 0 and 1. The 9 ROIs have values [1,9].

for i,s in enumerate(new_scalars):
  if old_scalars[i]: #for all nonzero values, e.g. ROIs
    new_scalars[i]=old_scalars[i]

#this is not the most efficient but it is fast enough that it was not worth it to me to write a better list comprehension

self.controller.ds_orig.dv_3d.syrf_rh.mlab_source.scalars = new_scalars
```

At this point, the color scheme is not very good.  I wanted high contrast within my regions, so I manually created the following color table.

```
l=['#555555','#ffff33','#ff3300','#9933ff','#66ffff','#ffaa00','#339933','#ccff66','#cc99cc','#888888']

from matplotlib.colors import LinearSegmentedColormap
lm=LinearSegmentedColormap.from_list('useless_name_parameter',l)

import numpy as np
lt=lm(np.linspace(0.,1.,10),bytes=True)
   #create a colormap with 10 equally spaced entries

self.controller.ds_orig.dv_3d.syrf_rh.module_manager.scalar_lut_manager.lut.table=lt
self.controller.ds_orig.dv_3d.syrf_rh.module_manager.scalar_lut_manager.number_of_colors=10
```

There was also some minor postprocessing to set the proper viewing angle and background color

```
from mayavi import mlab
mlab.view(distance='auto',azimuth=10,elevation=80)
self.controller.ds_orig.dv_3d.scene.background=(.15,.15,.15)
mlab.draw()
```

The result looks like this, done on a sample subject:

![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_5.png)

If you've done the tutorial on fsaverage5, the result looks like this (The resolution is considerably lower because fsaverage5 is sampled to orders of magnitude fewer vertices than real subjects):

![](http://techhouse.org/~nietzsche/cvu/cvu_tut_cr_6.png)

cvu is not be the best tool for this job. In retrospect, it could be done pretty easily using pysurfer alone. But at the time I first did this analysis, cvu was the tool I was most familiar with, and I decided to do it in cvu so that I could create a tutorial that exposes some of cvu's internals.