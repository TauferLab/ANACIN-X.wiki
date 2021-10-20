
Visualization methods like those described on the ['Visualizations'](https://github.com/TauferLab/ANACIN-X/wiki/Visualization) wiki page can be used to produce figures like those in the publications listed in the [publications](https://github.com/TauferLab/ANACIN-X/wiki/Additional-Project-Details#publications) section of the ['Additional Project Details'](https://github.com/TauferLab/ANACIN-X/wiki/Additional-Project-Details) wiki page, particularly the paper "[Identifying Degrees and Sources of Non-Determinism in MPI Applications via Graph Kernels.](https://ieeexplore.ieee.org/abstract/document/9435018)".  If the user has access to the applications miniAMR and MCB, such visualizations can be reproduced in the following manners.

1. For Figure 17, corresponding to visualizations of the kernel distance time series for MCB, run the kdts visualization script for external applications. (i.e., use the 'visualize_kernel_distance_time_series.py' script in the manner described [here](https://github.com/TauferLab/ANACIN-X/wiki/Visualization#external-application-data-visualization))
2. For Figure 14, corresponding to visualization of callstacks from the miniAMR tool, run the callstack visualization script for external applications. (i.e., use the 'visualize_callstack_report.py' script in the manner outlined in the manner [here](https://github.com/TauferLab/ANACIN-X/wiki/Visualization#external-application-data-visualization))
3. For Figure 13, corresponding to visualization of kernel distances across different miniAMR time steps, the 'visualize_kernel_distance_time_series.py' script can also be used, but must be accompanied by what are called 'application events' specific to miniAMR.  For miniAMR, these application events are the number of blocks transferred per mesh refinement in a pickle file format.  This is seen in the line showing the '# of Blocks Transferred per Mesh Refinement' in the referenced figure.  The following command shows how to pass these application events into the visualization script.

```
python3 visualization/visualize_kernel_distance_time_series.py [Path to 'kdts.pkl' file with file name. This can be found in the directory that stores all your run directories.] --plot_type=box --application_events=blocks_transferred.pkl
```

To reproduce visualizations like those displayed in the publication "[ANACIN-X: A Software Framework for Studying Non-determinism in MPI Applications.](https://www.sciencedirect.com/science/article/pii/S2665963821000634)", see the ANACIN-X Code Ocean repository [here](https://codeocean.com/capsule/0309009/tree/v3)

