In this tutorial, I describe some scripting that I did inside CVU in order to generate a figure for a real paper.

Our group used MEG to examine synchrony between cortical regions in a task based study. This tutorial is about visualizing the ROIs themselves. We had a small number of ROIs that were central to our hypotheses, and we simply wanted to show their spatial extents.

One of these regions was defined using a functional localizer task for each subject. It consisted of several vertices that were most activated in the brain in response to this task. Each of the other regions is a frontal region from the Destrieux (aparc.a2009s) atlas.

I could have written a standalone script to do this using mne-python or nibabel to load the surfaces and colored in all the vertices manually. However, this would have been unnecessary work in my case because cvu does a considerable amount of this task for me. Specifically, it loads the surface in mayavi and defines vertices corresponding to the ROIs.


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

This does not span the entire surface, but it does not matter, cvu will allow such [[degenerate parcellations|Creating degenerate annotations using UMCD]].