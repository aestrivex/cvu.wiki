cvu is hosted on pypi (the python packages index) and github.

### Dependencies

cvu has the following dependencies:
* numpy/scipy
* wxpython
* traits
* traitsui (and pyface, enable)
* matplotlib
* mayavi (and tvtk)
* chaco
* bctpy
* mne-python

Other than bctpy and mne-python, these packages should largely be available from most scientific python distributions including canopy/epd, anaconda, and python(x,y), though note that python(x,y) is only available for windows. Note that the free version of canopy does not include mayavi, and you may have to use canopy's package manager to login and manually install it (or alternately, build mayavi yourself).

If you have not selected a python scientific python distribution and want to pick one for use with cvu, my recommendation is to use Canopy. The reason I recommend Canopy is because anaconda does not currently ship with wxpython. Recently I have gotten cvu to work with the Qt backend, however the wx backend is still a bit more refined.

bctpy and mne-python are more specialized tools that do not come with typical scientific python distributions and you may have to install them yourself. mne and bctpy can be easily installed by using easy-install or pip (`pip install mne`; `pip install bctpy`).

### Distribution

You can download cvu with tools such as pip and easy-install. However, these tools only install the package into your python installation, and not the accompanying launcher or installer scripts. Installing cvu in this way does allow you to use the library in your python installation, for instance `from cvu import preprocessing`. However, cvu's [[scripting]] features were not designed to be used in this way; cvu was designed to be a standalone application and not a library.

An alternative acquisition method is to download the (source) package from pypi, and then run the launcher script `run` from the directory, using your scientific python distribution of choice. This does not need to be done inside the python installation and no compilation is necessary.

In the near future, I will look into providing cross-platform installers to facilitate this process considerably, especially on windows and OS X.