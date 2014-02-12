You have some fMRI data that you'd like to visualize in cvu. You know how to run a first-level analysis and define seeds, but you don't have any idea how to extract data from regions corresponding to a specific parcellation. This tutorial is for you.

I strongly recommend using one of the Lausanne parcellations as described in (Cammoun et al. 2012). Here are some reasons why:
* These parcellations exist on several resolutions: parcellations exist for 66, 133, 241, 483, and 998 nodes. One of these scales is likely to be appropriate for your analysis.
* They come with cvu and its pretty easy to extract many types of data to these parcellations -- especially fMRI data analyzed with FSFAST.
* Making your own parcellation is very hard.

Nonetheless, these parcellations have limitations, and some research questions might require the use of even finer parcellations, or those based on functional rather than anatomical schemes. I can't help you much there. But I will tell you how to extract data from the lausanne parcellations in a few ways.