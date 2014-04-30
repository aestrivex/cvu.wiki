cvu was built with the intention of incorporating network statistics into the visualization. cvu distinguishes between two types of network statistics: modular structure, and scalars.

Modular structure is the partitioning of the network into related (i.e., interconnected) communities. Correctly partitioning a network into an optimal subset of communities is known to be an NP-complete problem; however, there are numerous approximation algorithms available in the scientific literature on graph theory to rapidly estimate community structure. Most of these algorithms are global optimization algorithms focusing on the maximization of modularity, which is the proportion of edges falling within community boundaries and the set of all possible edges. There are a variety of other algoithms, but the algorithms included in cvu to automatically estimate modular structure are of this type and basically they do a good job. Modular structure is visualized specially.

Scalar statistics are almost anything that is not modular structure. Specifically, in cvu scalar statistics are any scalar nodewise measure of the network -- that is, every node in the network has assigned to it a scalar value. For instance, node degree is a scalar measure. (It is worth noting that modular structure can also be coded as a scalar measure -- for instance, any node in module 6 takes value 6 and so on. This is in fact exactly how most algorithms treat it. That said, the discrete value has no quantitative meaning and a specialized, discrete visualizations of modular structures is more suitable.)

### Calculating statistics

cvu provides a basic array of network statistics that can be calculated natively, in addition to modular structure. These statistics are calculated using [bctpy](https://github/aestrivex/bctpy). To calculate either modular structure or scalar statistics, click on `calculate stats`.

![](http://techhouse.org/~nietzsche/cvu/cvu_stat_1.png)

The calculation window provides a few options -- notably, it either generates statistics, or modules. If modules, it will overwrite any existing modules in the dataset; if statistics, it will overwrite any existing statistics in the dataset. If it calculates statistics, the specific statistics that are calculated are those listed in the corresponding dataset's options menu:

![](http://techhouse.org/~nietzsche/cvu/cvu_opts_4.png)

Note that a few of these measures (namely, modularity, participation coefficient, and within-module degree) are dependent upon modular structure. The within-module degree is a measure of node degree exclusive to the network inside a particular modular structure. In order to calculate this, the modular structure must be already specified -- that is, the dataset must already have a modular structure attached to it (typically by having just calculated it beforehand). If these measures are specified but no modular structure exists, the program will return an error.

There is also an optional threshold, which will threshold some of the connections in the adjacency matrix before doing the calculation. This threshold works the same as the threshold in the [[options]] menu, except that it only applies to the calculation of modules or scalar statistics. To not enforce a threshold, set it to 0.

### Loading scalars

The number of network measures that can be calculated in bctpy is limited by the number of network measures that have been implemented, documented, and discovered. Furthermore, they are limited by the algorithms that have been implemented, which are sometimes approximations of the true values of interest.

For this reason, network statistics -- both modules and scalars can additionally be loaded as common matrix files. For instance, if you were developing an improvement on node degree called the pairwise-mega-awesome-degree, you could calculate that measure in MATLAB (or python, or FORTRAN, or whatever you like), store the result in a common matrix format (MATLAB, numpy, or text file), as an Nx1 matrix, and then load the measure into CVU.

![](http://techhouse.org/~nietzsche/cvu/cvu_stat_2.png)

The process to do this is almost identical to that of loading an NxN adjacency matrix, except the scalar values are size Nx1 and not NxN. The ordering file specifies the ordering of nodes in the scalar matrix, and if no ordering file is specified then the scalar matrix is assumed to already be in the same order as the parcellation (for more information see [[ordering files|Concepts#ordering files]])

If the measure is a scalar, you will need to give it a name. The reason why will be shown shortly.