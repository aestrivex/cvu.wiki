The [[UCLA multimodal connectivity database (UMCD)|http://umcd.humanconnectomeproject.org/]] is a very cool thing. It is a database where the processed adjacency matrices for a variety of multi-modal connectomics studies are available for anyone to download. The database can produce embedded network visualizations using mayavi, although cvu's visualizations have more features.

Like cvu, UMCD represents its connectomes using an NxN connectivity matrix. However instead of providing an annotation or label files to denote the parcels used, UMCD's datasets come with a text file describing the ROI names in order (basically an ordering file as in cvu, except not necessarily compliant with [[cvu's rules about handling hemispheres|Usage details (advanced)#ordering files]]), and an Nx3 matrix describing the ROI centers in XYZ coordinates, in the same order, which is unlike anything in cvu.  In cvu, ROI locations are determined by the parcellation, which indicates their location on the surface which is then extracted.

Determining the ROI locations by allowing the user to specify them as anything is problematic because they may not correspond to the same coordinate space. Instead of allowing this as input, I devised a workflow for dealing with this type of data. The basic idea is to create a "degenerate" annotation which has a bunch of labels at the closest locations possible to the ROIs specified, but most of the annotation remains blank, without any labels assigned.

In more detail, the steps required are as follows:

* 1. If the ROI centroids are in some arbitrary coordinate space the user needs to transform them into the anatomical space.
* 2. For each node, create a label file with exactly one vertex corresponding to a point at the minimum distance on the label from the ROI centroid.
* 3. Create an annotation based on these labels.
* 4. Create an ordering file similar to the ordering file provided but compliant with cvu's rules about hemispheres and labels

A short python script is provided to do steps 2-4.

This script, along with a sample dataset collected from UMCD in this way, is provided at `path_to_cvu/docs/tutorials/degenerate_annotation`.  This dataset, along with the rest of the data that I played around with on UMCD, satisfies (1) automatically; the atlas it is defined in is already in anatomical space.

The script requires the (text) file containing ROI coordinates, the (text, non-compliant) ordering file containing ROI names, and the left and right surfaces. It produces a left and right annotation, and a compliant ordering file. The name of the output annotation (to be input into cvu) is `nki`.

```
#!/usr/bin/env python

import numpy as np
import mne

names_file='nki_region_names.txt'
centers_file='nki_region_centers.txt'
surface='pial'

new_names_file='nki_region_names_fix.txt'
annot_name='nki'


names=[]

with open(names_file,'r') as fd:
	for ln in fd:
		names.append(ln.strip())

centers=np.loadtxt(centers_file)

lhsurf=mne.read_surface('lh.%s'%surface)
rhsurf=mne.read_surface('rh.%s'%surface)

labs_lh=[]
labs_rh=[]
region_nums={}

with open(new_names_file,'w') as fd:
	#find correct number for this label
	for i,(c,n) in enumerate(zip(centers,names)):
		if n in region_nums:
			nr=region_nums[n]+1
		else:
			nr=1
		region_nums[n]=nr

		if n[0]=='L':
			hemi='lh'	
			#name=n[5:]
			surf=lhsurf[0]
		elif n[0]=='R':
			hemi='rh'
			#name=n[6:]
			surf=rhsurf[0]
		else:
			fd.write('delete\n')
			continue

		#create unique entry in new names file
		name=('%s_%i'%(n,nr)).strip().replace(' ','_').lower()
		fd.write('%s_%s\n'%(hemi,name))

		#find closest vertex
		closest_vertex=-1
		dist=np.inf
		nr_collisions=2
		for i,v in enumerate(surf):
			vert_dist=np.linalg.norm(v-c)
			if vert_dist<dist:
				dist=vert_dist
				closest_vertex=i
			
			if vert_dist==dist:
				if np.random.random() < 1./nr_collisions:
					dist=vert_dist
					closest_vertex=i
				nr_collisions+=1

		#create label file with 1 vertex at closest vertex
		lab = mne.Label(vertices=(closest_vertex,),pos=c.reshape(1,3),hemi=hemi,
			name=name)
		if hemi=='lh':
			labs_lh.append(lab)
		else:
			labs_rh.append(lab)

mne.parc_from_labels(labs_lh, None, annot_fname='lh.%s.annot'%annot_name,
	overwrite=True)
mne.parc_from_labels(labs_rh, None, annot_fname='rh.%s.annot'%annot_name,
	overwrite=True)
```


Note that there is a little bit of "magic" in this script to handle ordering files. Specifically, it assumes that every ROI in the noncompliant ordering file starts with "L","l","R", or "r". This is true of the sample nki data but obviously isn't true of every dataset in general.


Notice also that this annotation includes some subcortical ROIs which are displayed on the nearest point on the surface, which this method of creating a degenerate annotation does not discriminate against.

![](http://techhouse.org/~nietzsche/cvu/cvu_tut_ucmd_1.png)